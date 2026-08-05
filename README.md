# Half Subtractor using Verilog

## Objective
Design and simulate a Half Subtractor using Verilog HDL.

## Theory
A Half Subtractor is a combinational logic circuit that subtracts one single-bit binary number (B) from another (A).

### Inputs
- A (Minuend)
- B (Subtrahend)

### Outputs
- Difference (D)
- Borrow (Bo)

### Boolean Expressions

Difference = A ^ B

Borrow = ~A & B

### Truth Table

| A | B | Difference | Borrow |
|---|---|------------|--------|
| 0 | 0 |     0      |   0    |
| 0 | 1 |     1      |   1    |
| 1 | 0 |     1      |   0    |
| 1 | 1 |     0      |   0    |

## Files

- half_subtractor.v → Verilog module
- half_subtractor_tb.v → Testbench
- simulation_output.txt → Expected simulation result

## Simulation Tools

- ModelSim
- Vivado Simulator
- Icarus Verilog
- GTKWave

## Compile

iverilog -o half_subtractor half_subtractor.v half_subtractor_tb.v

## Run

vvp half_subtractor

## View Waveform

gtkwave half_subtractor.vcd