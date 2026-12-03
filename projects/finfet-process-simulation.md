---
layout: project
title: Process Simulation of FinFET Devices and Planar NMOS
context: ES 247 IC Fabrication Processes · Prof. Nihar R. Mohapatra, IIT Gandhinagar
dates: Mar 2026 – Apr 2026
repo: https://github.com/isha2120/FinFET-Planar-NMOS-Process-Simulation
permalink: /projects/finfet-process-simulation/
---

Front-end process simulations of a 200 nm planar NMOS and a 3D double-fin FinFET in Synopsys Sentaurus Process Explorer, with the resulting structures measured and analysed.

## Planar NMOS

- Simulated the front-end flow of a 200 nm planar NMOS, covering shallow trench isolation, a 3 nm gate oxide, LDD and HDD implants and 50 nm spacers.
- Verified every dimension by metrology on the simulated cross-section, all within 1.5 % of target.
- Swept the gate length (200, 400 and 600 nm) and the gate oxide thickness (2.5, 3 and 3.5 nm).

## FinFET

- Built a 3D double-fin FinFET flow with a SiN hard-mask fin etch, oxide fill and CMP, a 3 nm high-k gate stack with a polysilicon gate, SiN spacers and raised source and drain epitaxy.
- Analysed the spacer ΔCD, which is largest at the top of the spacer, and the fin taper produced by an 85° etch angle, using Python post-processing of the extracted profiles.
- Varied the orientation-dependent epitaxial growth rates to study their effect on the shape and height of the raised source and drain.

**Tools:** Synopsys Sentaurus Process Explorer, Python
