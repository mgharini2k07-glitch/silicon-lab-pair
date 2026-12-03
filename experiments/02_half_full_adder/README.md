# Experiment 02: Half Adder and Full Adder

## Objective
Design and verify Half Adder and Full Adder circuits using Verilog HDL. Simulate the design using Icarus Verilog and synthesize it using Yosys.

## Design Description

### Half Adder
A Half Adder adds two 1-bit binary inputs (A and B).

- Sum = A XOR B
- Carry = A AND B

### Full Adder
A Full Adder adds three 1-bit inputs (A, B and Cin).

- Sum = A XOR B XOR Cin
- Carry = (A AND B) OR (B AND Cin) OR (A AND Cin)

The Full Adder is implemented using two Half Adder modules and one OR operation.

## Full Adder Truth Table

| A | B | Cin | Sum | Carry |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

## Tools Used
- Crucible by Ignytion
- Icarus Verilog
- GTKWave
- Yosys
- Ubuntu WSL2

## Simulation Results
All 8 input combinations were tested successfully.

**Result: ALL TESTS PASSED**

Waveform: `02_half_full_adder.vcd`

GTKWave layout: `02_half_full_adder.gtkw`

To view the waveform:

```bash
igny run gtkwave 02_half_full_adder.vcd
