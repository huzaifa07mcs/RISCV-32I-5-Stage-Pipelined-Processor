<div align="center">

# Five-stage RISC-V processor

**A 32-bit Verilog core with operand forwarding, load-use interlocks and branch recovery**

![ISA](https://img.shields.io/badge/RV32I-12_instructions-214469)
![RTL](https://img.shields.io/badge/RTL-Verilog-166b79)
![Simulation](https://img.shields.io/badge/XSim-40%2F40_pipeline_checks-16734a)

[Run the simulation](#run-the-simulation) · [Trace a hazard](#trace-a-hazard) · [Verification](#verification) · [RTL schematic](RTL%20Schematic.png)

</div>

Follow a program from instruction fetch to register writeback. The [pipelined core](rtl/PipelinedTop.v) overlaps five instructions and resolves dependencies in hardware. A [single-cycle design](rtl/SingleCycleTop.v) provides a simpler way to follow the same datapath operations.

## Architecture

```mermaid
flowchart LR
    F["IF · Fetch"] -->|IF/ID| D["ID · Decode"]
    D -->|ID/EX| E["EX · ALU & branch"]
    E -->|EX/MEM| M["MEM · Load & store"]
    M -->|MEM/WB| W["WB · Writeback"]
    M -. bypass .-> E
    W -. bypass .-> E
    E -. redirect PC .-> F
```

| Component | Implementation |
| --- | --- |
| [Datapath](rtl/PipelinedDatapath.v) | In-order execution with four pipeline registers |
| [Register file](rtl/RegisterFile.v) | 32 integer registers, with `x0` fixed at zero |
| [Instruction memory](rtl/InstructionMemory.v) | Separate program image loaded from `program.mem` |
| [Data memory](rtl/DataMemory.v) | 256 × 32 bits by default, synchronous writes and combinational reads |
| [Control](rtl/MainControl.v) | Sequential fetch until a taken branch or jump redirects the PC in EX |

The core implements a **subset of RV32I**. The [test program](Test%20Programs/Pipelined_Test_Instructions.md) uses these 12 instructions.

| Arithmetic and logic | Memory | Control flow |
| --- | --- | --- |
| `ADD` `SUB` `ADDI` `AND` `OR` `XOR` `SLT` | `LW` `SW` | `BEQ` `BNE` `JAL` |

## Run the simulation

From the repository root, use PowerShell with Vivado's `xvlog`, `xelab` and `xsim` on PATH. Use a fresh simulation directory to keep generated files separate from the RTL. These commands use Vivado 2019.1.

```powershell
New-Item -ItemType Directory sim | Out-Null
Copy-Item 'Test Programs/Pipelined_Hex.mem' sim/program.mem
Push-Location sim
$rtl = (Get-ChildItem ../rtl -Filter '*.v' | Where-Object { $_.Name -notlike 'Single*' }).FullName
xvlog @rtl ../tb/tb_PipelinedTop.v
xelab --timescale 1ns/1ps tb_riscv_top -s demo
@('run 6 us', 'quit') | Set-Content -Encoding ascii limit.tcl
xsim demo -tclbatch limit.tcl
Pop-Location
```

Look for **ALL 40 CHECKS PASSED** in the transcript. The [testbench](tb/tb_PipelinedTop.v) checks the machine state after 500 cycles. The final branch loops forever and the clock keeps running, so use a bounded run in the GUI too.

## Trace a hazard

Open the [waveform configuration](Verification%20Results/Full%20Waveform.wcfg) in XSim and follow these two instruction pairs by PC.

**1. Forward an ALU result without stalling**

```asm
# PC 0x20
add x9, x1, x2     # 5 + 10 = 15
sub x10, x9, x3    # consumes 15 immediately
```

The [forwarding unit](rtl/Forwarding_Unit.v) selects the newer EX/MEM result for the first operand of `sub`. Watch `debug_ForwardA` for `10`. A matching MEM/WB result has lower priority (`01`).

**2. Wait one cycle for a load**

```asm
# PC 0x5c
lw  x22, 4(x0)     # byte address 4 selects word 1
sub x23, x22, x2   # 5 - 10 = -5
```

The loaded value arrives too late for the next EX cycle. The [hazard detector](rtl/HazardDetectionUnit.v) asserts `debug_stall` for one cycle, holding the PC and IF/ID while inserting a bubble into ID/EX. Forwarding then supplies the value.

For a taken branch or `JAL`, watch `debug_flush`. The core discards both younger instructions and restarts fetch at the target. `JAL` also saves PC + 4.

## Verification

| XSim 2019.1 run | Observed result | Scope |
| --- | --- | --- |
| [Pipeline](tb/tb_PipelinedTop.v) | **40/40 passed** | Final values of x1–x31 and nine memory words |
| [Data memory](tb/tb_DataMemory.v) | **9/9 passed** | Read/write behavior, boundary access and address aliasing |
| [Single cycle](tb/tb_SinglecycleTop.v) | Completed at 515 ns | Trace only, using [its own image](Test%20Programs/Single_Cycle_Hex.mem) as `program.mem` |

### Why the memory index matters

The ALU produces byte addresses. In the default 1 KiB memory, bits `[9:2]` select the word. Byte addresses 0 and 256 must reach words 0 and 64. The earlier `[7:0]` index sent both accesses to word 0. The regression checks both the destination and the original value at word 0.

Run the memory test from the repository root with the same tools.

```powershell
xvlog rtl/DataMemory.v tb/tb_DataMemory.v
xelab --timescale 1ns/1ps tb_DataMemory -s memory_test
xsim memory_test -runall
```

These directed tests cover the supplied programs. Full ISA conformance, misaligned access traps and FPGA timing are outside their scope. The memory index assumes the default depth.

<details>
<summary>Archived waveforms and design notes</summary>

[Waveform 1](Verification%20Results/Waveform%201.png) · [Waveform 2](Verification%20Results/Waveform%202.png) · [Waveform 3](Verification%20Results/Waveform%203.png) · [Waveform 4](Verification%20Results/Waveform%204.png)

[Execution capture](Verification%20Results/Execution%20Results.png) · [Module specifications](docs/) · [Earlier simulation report](Verification%20Results/Simulation%20Test%20Results.md)

The earlier report uses a different cycle count and stopping condition. The current 500-cycle window includes repeated execution of the final branch. Its cycle count cannot be used directly as a program performance measurement.

</details>

## License

This educational project has no license file. Contact the author for reuse permissions.
