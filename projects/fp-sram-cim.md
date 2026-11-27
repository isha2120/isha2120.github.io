---
layout: project
title: Floating-Point SRAM Compute-in-Memory Macro (28 nm)
context: Prof. Joycee Mekie, IIT Gandhinagar
dates: Oct 2026 – Nov 2026
repo: https://github.com/isha2120/FP-CIM-SRAM-28nm
permalink: /projects/fp-sram-cim/
---

Transistor-level implementation of a BF16 floating-point compute-in-memory SRAM bank on a 28 nm CMOS PDK, based on *A 28-nm Floating-Point SRAM-CIM Macro With In-Array Shifting for Exponent Normalization and Mantissa Alignment Based on Exponent Midrange* (IEEE TVLSI 2026).

## Datapath

- Implemented the complete datapath at transistor level, covering in-array exponent addition, maximum and midrange exponent search, and mantissa alignment and accumulation, integrated into the full 5-step MAC flow.
- Built the exponent arrays (WEA/SESA, 8 × 8, 9T) with bit-serial full adders and carry DFFs, streaming weight exponents in-array and writing the exponent sums back to the SESA.
- Built the mantissa shift arrays (MSA 10T, MSRA 9T) for bidirectional alignment of each product to the exponent midrange (E<sub>max</sub> − 4), halving the alignment cycles compared with aligning to E<sub>max</sub>.
- Designed the maximum exponent-sum search normalizer (ping-pong LIFO, bitwise dynamic comparator, OR tree) and verified MSB-first row elimination.
- Designed the subtraction counter for shift sequencing and the adder tree for accumulation.

## Bitcells

- Designed left- and right-shiftable 9T SRAM bitcells and a left/right-shiftable 10T bitcell, verifying contention-free writes, 3-phase charge-transfer in-array shifting and a self-restoring 8-cycle shift ring.
- Characterized the bitcells with butterfly-curve analysis, obtaining an HSNM of 335 mV and a WSNM of 644 mV at TT and 0.9 V, and verified them across five process corners (TT, FF, SS, FS, SF) and temperature.

## Debugging

A leakage failure on the comparator's dynamic node falsely eliminated rows. It was fixed with a buffer and a weak PMOS keeper (W = 100 nm, L = 60 nm), and the full macro was then characterized across all five PVT corners and the temperature range.

**Tools:** Cadence Virtuoso, Spectre
