# 8-Bit Unsigned Multiply-Accumulate (MAC) Unit

**Transistor-Level Design | Cadence Virtuoso | GPDK 90 nm**

## Overview

This project implements an **8-bit unsigned Multiply-Accumulate (MAC) unit** at the transistor level using Cadence Virtuoso and the GPDK 90 nm technology library.

The MAC unit performs the operation:

\[
ACC \leftarrow ACC + (A \times B)
\]

It consists of an 8×8 multiplier, a 16-bit final adder, a product register, a 17-bit accumulator adder, and a 17-bit accumulator register.

Two implementations are developed:

- **UMAC:** Conventional unsigned MAC architecture with a common clock driving both registers.
- **USMAC:** Modified UMAC architecture incorporating a four-stage 500 ps delay chain (CLK1–CLK4) and clock-gating cells on the register clocks.

## Architecture

The overall architecture consists of the following functional blocks:

```text
 A, B
  |
  v
+------------------+
|    mult_core     |
|  8x8 Multiplier  |
+------------------+
  | S, C
  v
+------------------+
|  final_adder16   |
|   16-bit Adder   |
+------------------+
  | Product P
  v
+------------------+
|   register16     |
| Product Register |
+------------------+
  | P
  v
+------------------+       +------------------+
|   mac_adder17    | <-----|  register17      |
|   17-bit Adder   |       | Accumulator      |
+------------------+       +------------------+
  | O
  +------------------------>|
                            |
                            v
                            X
```

## Module Description

| Module | Description |
|:---|:---|
| `mult_core` | 8×8 multiplier using partial products and a Wallace tree to generate sum (S) and carry (C). |
| `final_adder16` | 16-bit adder that combines S and C to generate the product P. |
| `register16` | Stores the 16-bit multiplication result. |
| `mac_adder17` | 17-bit adder that adds the product P to the accumulator value. |
| `register17` | Stores the 17-bit accumulated result and feeds it back to the adder. |
| `dff` | Transmission-gate master-slave D flip-flop. |

## Design Variants

### 1. UMAC – Unsigned Multiply-Accumulate

- Uses 8-bit unsigned inputs A and B.
- Uses a 17-bit accumulator.
- Both registers are driven by a common clock.
- Performs multiplication followed by accumulation.

### 2. USMAC – Unsigned MAC with Clock Gating

- Based on the UMAC architecture.
- Incorporates a four-stage delay chain.
- Uses CLK1, CLK2, CLK3 and CLK4.
- Each delay stage has a nominal delay of 500 ps.
- Incorporates clock-gating cells on the register clocks.

## Design Specifications

| Parameter | Specification |
|:---|:---|
| Input A | 8-bit unsigned |
| Input B | 8-bit unsigned |
| Product | 16-bit |
| Accumulator | 17-bit |
| Output X | 17-bit |
| Technology | GPDK 90 nm |
| NMOS | `nmos1v` |
| PMOS | `pmos1v` |
| Channel Length | 100 nm |
| Supply Voltage | 1 V |
| Clock Frequency | 333.33 MHz |
| Clock Period | 3 ns |
| Clock Duty Cycle | 50% |
| Transient Simulation | 30 ns |

## Functional Verification

The MAC operation was verified using transient simulations in Cadence Virtuoso with Spectre APS.

Since the accumulator starts from an arbitrary initial value, functional correctness was checked by measuring the accumulated output step for different input combinations.

| A | B | Expected Product | Measured Step |
|:---:|:---:|:---:|:---:|
| 3 | 2 | 6 | 6 |
| 5 | 7 | 35 | 35 |
| 12 | 10 | 120 | 120 |

The measured accumulation steps match the expected multiplication results.

## Tools and Technologies

- Cadence Virtuoso
- Cadence Spectre APS
- GPDK 90 nm Technology Library
- Transistor-Level CMOS Design
- Transient Simulation

## Reference

**Design and Analysis of a Novel 8×8 Bit Signed/Unsigned Synchronous MAC Architecture Using Clock Gating Scheme for Fixed-Point Arithmetic**

ICICS 2018.

DOI: [10.1109/ICICS.2018.00092](https://doi.org/10.1109/ICICS.2018.00092)
