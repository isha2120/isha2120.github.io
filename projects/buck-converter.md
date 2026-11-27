---
layout: project
title: Closed-Loop Synchronous Buck Converter
context: Project Course · Prof. Madhav Pathak, IIT Gandhinagar
dates: Jan 2026 – Apr 2026
repo: https://github.com/isha2120/Buck-Converter-Design
permalink: /projects/buck-converter/
---

Design and simulation of a 48 V to 12 V synchronous buck converter, undertaken to study power electronics and MOSFET gate driver design.

## Design

- Designed the converter for continuous conduction mode (CCM) in TINA-TI, with a bootstrap gate driver for the high-side MOSFET and dead time to prevent shoot-through.
- Analysed the conduction and switching losses of the power stage.
- Designed a Type III compensator to remove steady-state error and improve phase margin, verifying closed-loop stability through Bode analysis and the transient response to a 1 A to 500 mA load step.

## Results

At a switching frequency of 100 kHz, the converter achieved:

- Output ripple below 10 mV.
- Inductor current ripple below 30%.
- 93% efficiency.

**Tools:** TINA-TI, LTspice
