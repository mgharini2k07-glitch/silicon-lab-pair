# Experiment 01: Half Adder

## Objective
Design and verify a Half Adder using Verilog HDL, simulate using Icarus Verilog, and synthesize using Yosys.

## Design Description
A Half Adder is a combinational circuit that adds two 1-bit binary inputs (A and B) and produces Sum and Carry outputs.

- Sum = A XOR B
- Carry = A AND B

## Truth Table

| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

## Tools Used
- Crucible by Ignytion
- Icarus Verilog
- GTKWave
- Yosys
- Ubuntu WSL2

## Simulation Results
All four input combinations were tested successfully.

**Result: ALL TESTS PASSED**

Waveform: `01_half_adder.vcd`

To view the waveform:

```bash
igny run gtkwave 01_half_adder.vcd
```

## Synthesis Results

| Parameter | Result |
|---|---:|
| Total wires | 4 |
| Wire bits | 4 |
| Total ports | 4 |
| Logic cells | 2 |
| AND gates | 1 |
| XOR gates | 1 |

Synthesized netlist: `synth_half_adder.v`

## Files Included
- `design.v` – RTL design
- `tb_design.v` – Testbench
- `yosys_synthesis.tcl` – Synthesis script
- `01_half_adder.vcd` – Waveform
- `sim.vvp` – Compiled simulation
- `synth_half_adder.v` – Synthesized netlist

## Final Result
The Half Adder was successfully designed, simulated and synthesized. All four test cases passed.

**Status: COMPLETED**
