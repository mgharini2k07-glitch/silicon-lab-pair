# Experiment 03: 8-Bit Adder Circuit

## Objective
Design and verify an 8-bit Adder Circuit using Verilog HDL. Simulate the design using Icarus Verilog, observe waveforms using GTKWave, and synthesize the design using Yosys.

## Design Description

An 8-bit Adder is a combinational circuit that adds two 8-bit binary numbers along with a carry-in input.

### Inputs
- A – First 8-bit input
- B – Second 8-bit input
- Cin – Carry-in input

### Outputs
- Sum – 8-bit addition result
- Cout – Carry-out output

### Addition Equation

{Cout, Sum} = A + B + Cin

## Simulation Test Cases

| A | B | Cin | Sum | Cout |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 2 | 0 |
| 255 | 1 | 0 | 0 | 1 |
| 255 | 255 | 1 | 255 | 1 |
| 100 | 50 | 1 | 151 | 0 |
| 128 | 128 | 0 | 0 | 1 |
| 15 | 15 | 0 | 30 | 0 |

## Tools Used
- Crucible by Ignytion
- Icarus Verilog
- GTKWave
- Yosys
- Ubuntu WSL2

## Simulation Results

All 7 test cases were successfully verified.

**Result: ALL TESTS PASSED**

Waveform file: `03_adder_circuit.vcd`

GTKWave layout: `03_adder_circuit.gtkw`

## Synthesis Results

The design was successfully synthesized using Yosys.

Synthesized netlist: `synth_adder_8bit.v`

## Files Included
- `design.v` – Verilog RTL design
- `tb_design.v` – Testbench
- `yosys_synthesis.tcl` – Yosys synthesis script
- `03_adder_circuit.vcd` – Simulation waveform
- `03_adder_circuit.gtkw` – GTKWave layout
- `sim.vvp` – Compiled simulation
- `synth_adder_8bit.v` – Synthesized Verilog netlist

## Final Result

The 8-bit Adder Circuit was successfully designed, simulated and synthesized. All seven test cases passed.

**Status: COMPLETED**
