# 2×1 Multiplexer using Verilog

## Project Overview

This project implements a **2×1 Multiplexer (MUX)** using Verilog HDL.

A multiplexer is a combinational circuit that selects one of several input signals and forwards it to a single output line.

---

## Truth Table

| Select (S) | Output (Y) |
|------------|------------|
| 0 | A |
| 1 | B |

---

## Boolean Expression

Y = S'·A + S·B

---

## Verilog Files

- `mux2x1.v` – Verilog design module
- `mux2x1_tb.v` – Testbench
- `simulation/` – Simulation waveform and output

---

## Tools Used

- Verilog HDL
- ModelSim / Vivado Simulator / Icarus Verilog
- GTKWave (optional)

---

## Circuit Diagram

```
         A ----\
                \
                 >---- Y
                /
         B ----/

          S (Select)
```

---

## Expected Output

| A | B | S | Y |
|---|---|---|---|
|0|0|0|0|
|0|1|0|0|
|1|0|0|1|
|1|1|0|1|
|0|0|1|0|
|0|1|1|1|
|1|0|1|0|
|1|1|1|1|

---

## Author
