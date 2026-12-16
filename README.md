# RISC201 Processor Design

RISC201 is an educational 32-bit processor simulator written in C++20. It implements a custom instruction set, a two-pass assembler, a disassembler, and a cycle-by-cycle debugger. The same assembly program can run on a 4-stage or 6-stage pipeline with either horizontal or vertical microprogrammed control.

**CSC201 · Computer Architecture and Organisation · IIT Roorkee**

[Quick start](#quick-start) · [Architecture](#architecture) · [Debugger](#debugger) · [Benchmarks](#benchmarks) · [Tests](#tests)

## Quick start

Use a C++20-capable `g++` and GNU Make. Run the following commands in Bash on Linux or Windows Subsystem for Linux (WSL).

```bash
git clone https://github.com/Avinava-Chowdhury/RISC201-ProcessorDesign.git
cd RISC201-ProcessorDesign
make
mkdir -p build
./asm_tool benchmarks/bench_sum.s build/bench_sum.hex --hex --sym build/bench_sum.sym
./disassembler.exe build/bench_sum.hex build/bench_sum.dis.s --hex --addr
./sim
```

At the debugger prompt, enter the following commands.

```text
load build/bench_sum.hex
continue
regs
stats
quit
```

The program adds the integers from 1 through 100. Register `r2` should contain `0x000013BA` (5050), and `stats` should report `HALTED (clean)`.

The assembler writes raw binary by default. Use `--hex` to produce the text format the simulator loads. The optional `--sym` file enables label breakpoints when it shares the name and directory of the `.hex` file. The disassembler reads raw binary by default and accepts `--hex` for text input. Use `--addr` to include addresses and machine words in the listing.

<details>
<summary>Build and run in native Windows PowerShell</summary>

From the repository root, run these commands with a MinGW-w64 `g++` that supports C++20.

```powershell
$flags = @('-O2', '-std=c++20', '-Iisa', '-Ialu', '-Iassembler', '-Isimulator', '-Idebugger', '-Idisassembler')
g++ @flags simulator/main.cpp simulator/cpu.cpp simulator/branch_predictor.cpp simulator/horizontal_microcode.cpp simulator/vertical_microcode.cpp alu/ALU.cpp isa/ISA.cpp -o sim.exe
g++ @flags assembler/main.cpp assembler/assembler.cpp assembler/pass1.cpp assembler/pass2.cpp assembler/tokenizer.cpp isa/ISA.cpp -o asm_tool.exe
g++ @flags disassembler/main.cpp disassembler/disassembler.cpp isa/ISA.cpp -o disassembler.exe
New-Item -ItemType Directory -Force build | Out-Null
.\asm_tool.exe benchmarks/bench_sum.s build/bench_sum.hex --hex --sym build/bench_sum.sym
.\disassembler.exe build/bench_sum.hex build/bench_sum.dis.s --hex --addr
.\sim.exe
```

Enter the same debugger commands shown above. Use Bash or WSL for the automated shell-based tests.

</details>

## Architecture

| Component | Implementation |
| --- | --- |
| Instruction set | Fixed 32-bit words with 33 mnemonics and 30 assigned primary opcodes. `fadd`, `fsub`, `fmul`, and `fdiv` share one opcode and select the operation using a 2-bit function field. |
| Registers and memory | Sixteen 32-bit registers, including `sp` (`r14`) and `ra` (`r15`). The simulator models 16 KiB of instruction memory and 64 KiB of data memory. `cmp` sets the `E` and `GT` flags used by `beq` and `bgt`. |
| Arithmetic | Integer arithmetic, logic, shifts, and rotates, plus a software IEEE 754 binary32 FPU. Selectable algorithms include carry-lookahead and ripple-carry addition, radix-4 Booth and iterative multiplication, and restoring and non-restoring integer division. |
| Pipelines | The 4-stage pipeline uses `IF → ID → EX → MEM/WB`. The 6-stage pipeline uses `IF → ID → RR → EX → MEM → WB`, with a dedicated register-read stage. Both model operand forwarding, load-use stalls, and control-flow flushes. |
| Control units | Horizontal microcode represents control signals directly. Vertical microcode packs control fields into 16-bit words and decodes them before use. Both control units support both pipeline depths. |
| Branch prediction | An optional PC-indexed table of 256 two-bit saturating counters predicts `beq` and `bgt`. The predictor starts disabled, with sequential fetch as the baseline. |
| Stack and faults | The 16 KiB stack grows downward from `0x10000` to `0xC000`. Runtime checks catch stack overflow and underflow, writes into the free stack region, unaligned or out-of-bounds word accesses, invalid instructions, and integer division by zero. |

The assembler resolves labels, supports `.word`, and expands `push`, `pop`, and `li` into machine instructions. End standalone programs with `halt` for a clean stop. The bundled [`demo.s`](demo.s) illustrates a loop and subroutine call and ends with `nop`. Add `halt` after the final `nop` in a working copy if you want to run that demo to completion.

## Debugger

| Task | Commands |
| --- | --- |
| Select a pipeline and control unit | `mode 4`, `mode 6`, `cu h`, `cu v` |
| Execute or pause | `step 1` retires one instruction, `tick 1` advances one cycle, and `continue` runs until a stop condition. |
| Inspect architectural state | `regs`, `mem 0x0 4`, `stack`, `disasm 0x0` |
| Set breakpoints and watchpoints | `break loop`, `break list`, `watch 0x0` |
| Inspect hazards and timing | `pipe`, `stats`, `diagram 12 16`, `timeline csv build/timeline.csv` |
| Inspect microcode | `ucontrol compare`, `ucontrol vertical`, `utrace on`, `micro` |
| Inspect the branch predictor | `bp on`, `bp off`, `bp stats`, `bp table` |
| Compare ALU implementations | `alu list`, `alu compare mul 12345 7 1000` |

The debugger starts in 4-stage horizontal mode. Changing the pipeline, control unit, or predictor resets execution, so set those options before running the program. For example, enter the following in a fresh debugger to stop at `loop` in 6-stage vertical mode. This uses the `.sym` file generated in the quick start.

```text
mode 6
cu v
load build/bench_sum.hex
break loop
continue
pipe
```

## Benchmarks

Run these commands from the repository root after the quick start. The first comparison checks that both pipelines reach the same final architectural state. The second repeats that check with prediction off and on for both pipelines.

```bash
./asm_tool benchmarks/bench_branchy.s build/bench_branchy.hex --hex
./sim --compare build/bench_branchy.hex --csv build/pipeline-comparison.csv
./sim --compare-bp build/bench_branchy.hex --repeats 7 --csv build/branch-comparison.csv
```

With the default horizontal control unit and ALU settings, [`bench_branchy.s`](benchmarks/bench_branchy.s) finished with `r2 = 20` in all four configurations. Each run retired 423 instructions.

| Pipeline | Prediction off | 2-bit prediction | Cycle reduction |
| --- | ---: | ---: | ---: |
| 4-stage | 545 cycles | 489 cycles | 10.28% |
| 6-stage | 666 cycles | 554 cycles | 16.82% |

Use [`bench_loaduse.s`](benchmarks/bench_loaduse.s) to see load-use stalls, [`bench_rawchain.s`](benchmarks/bench_rawchain.s) to examine forwarding, and [`bench_float.s`](benchmarks/bench_float.s) to exercise floating-point operations. Simulated cycles describe the CPU model. Host runtime measures how long the C++ simulator took to execute.

## Tests

From the repository root, run the regression suites in Bash or WSL.

```bash
make test
make test-branch
bash tests/benchmark_tests.sh
```

| Command | Coverage |
| --- | --- |
| `make test` | Stack and runtime faults, vertical microcode, assembler/disassembler round trips, and floating-point results |
| `make test-branch` | Saturating-counter transitions, branch recovery, and architectural-state agreement |
| `bash tests/benchmark_tests.sh` | Expected benchmark outputs and pipeline timeline consistency across both pipeline depths |

## Repository layout

| Path | Contains |
| --- | --- |
| [`isa/`](isa/) | Instruction definitions, encoding, and decoding |
| [`alu/`](alu/) | Integer ALU, software FPU, and algorithm selection |
| [`assembler/`](assembler/) and [`disassembler/`](disassembler/) | Assembly-to-machine-code translation and machine-code listings |
| [`simulator/`](simulator/) | CPU datapath, pipeline logic, microcode stores, and branch predictor |
| [`debugger/`](debugger/) | Debugger display, timelines, and comparison reports |
| [`benchmarks/`](benchmarks/) and [`tests/`](tests/) | Sample workloads and regression suites |

## Team and license

**Group 25CS1-G24** · Avinava Chowdhury, Khushi Agarwal, Swdha Gupta, Saanvi Chopra, and Seema Aslam Syed.

Developed under the supervision of **Professor Sudip Roy**, Department of Computer Science and Engineering, IIT Roorkee.

Released under the [MIT License](LICENSE).
