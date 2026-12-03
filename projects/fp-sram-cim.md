---
layout: project
title: Floating-Point SRAM Compute-in-Memory Macro (28 nm)
context: Prof. Joycee Mekie, IIT Gandhinagar
dates: Oct 2026 – Nov 2026
repo: https://github.com/isha2120/FP-CIM-SRAM-28nm
permalink: /projects/fp-sram-cim/
---

Transistor-level replication of the 28 nm BF16 compute-in-memory (CIM) SRAM macro of Zhao et al. [1], built as a 4-row bank in Cadence Virtuoso with the UMC 28 nm HPC PDK. The macro uses shiftable 9T/10T SRAM cell arrays for in-memory exponent normalization and bidirectional mantissa alignment. Done jointly with Anuj Choithani.

The architecture, the shiftable cells, the in-array shifting scheme, the exponent-midrange alignment and the maximum-search circuit are from [1]. Our work is their transistor-level implementation, the peripheral circuits needed to complete a working bank, the fix of a leakage failure and the verification across PVT.

## Work

- Verified the shiftable 9T/10T SRAM cells [1] (contention-free write, 3-phase charge-transfer shift, HSNM 335 mV), the weight-exponent array, the exponent-sum array written only by in-array shifting, and the maximum exponent-sum search circuit [1] (bit-serial adder, ping-pong LIFO unit, precharged CAN/comparator dynamic node).
- Designed the bit-serial subtractor, the per-row shift counters and the shift drivers, using the reference exponent MID = MAX − 4 [1] to limit mantissa alignment to 4 shift cycles, and the masking and adder tree that accumulate the aligned mantissas into a 14-bit result.
- Fixed a leakage failure on the CAN dynamic node, which falsely eliminated rows from the maximum search, with a buffer and a weak PMOS keeper (W = 100 nm, L = 60 nm).

## Results

- The full macro computes the expected accumulated result for all three full-chain test cases.
- Correct at the TT, FF, SS and FS corners from −40 to 125 °C at 150 MHz, and up to 1 GHz at TT.
- At TT the macro works down to 0.65 V at 150 MHz and 0.55 V at 50 MHz.
- The SF corner fails at every temperature, and also at 50 MHz, so the failure is not one of timing. It was traced to the CAN discharge path.

The repository has our schematics and waveforms for every block, each paper circuit credited to its figure in [1].

**Tools:** Cadence Virtuoso, Spectre

## Reference

[1] Q. Zhao, F. Jiang, Y. Yang, J. Ge, M. Long, C. Duan and Z. Lin, "A 28-nm Floating-Point SRAM-CIM Macro With In-Array Shifting for Exponent Normalization and Mantissa Alignment Based on Exponent Midrange," *IEEE Transactions on VLSI Systems*, 2026. [doi:10.1109/TVLSI.2026.3731472](https://doi.org/10.1109/TVLSI.2026.3731472)
