---
layout: project
title: Rail-to-Rail Input/Output CMOS Op Amp for a Low-Voltage Audio Driver (180 nm)
context: Analog Devices (ADI) – IIT Gandhinagar Mentorship Program · Prof. Tarun Kumar Agrawal (IIT Gandhinagar) and Aviral Singhal (ADI)
dates: Oct 2026 – Nov 2026
repo: https://github.com/isha2120/Rail-to-Rail-ICMR-Output-Swing-Audio-Driver-OpAmp
permalink: /projects/rail-to-rail-op-amp/
---

A two-stage rail-to-rail input/output CMOS operational amplifier in SCL 180 nm CMOS at a 1.8 V supply, designed to drive a 2 kΩ load with 50 pF to 100 pF in a battery-powered audio system. The topology is that of Hogervorst et al. [1], adapted to this supply and load. Done jointly with Anuj Choithani for EE 651 CMOS Analog IC Design.

## Work

- Designed the op amp with complementary differential pairs, constant-g<sub>m</sub> current control [1], [2], a folded-cascode summing stage with a floating current source [1], [3] and a feed-forward class-AB output stage [1], [3] with cascoded Miller compensation [1].
- Sized every transistor with the g<sub>m</sub>/I<sub>D</sub> methodology [4] from simulated SCL 180 nm device characteristics.
- Derived a 1:2.1 constant-g<sub>m</sub> current-mirror ratio from the simulated g<sub>m</sub>–I<sub>D</sub> characteristic of the input devices, in place of the square-law ratio of 1:3 [1], [2], keeping the input transconductance constant within 10 % across the 0.05–1.75 V input range.

## Results

In unity-gain configuration, for loads from 50 pF to 100 pF:

- 79.3 dB DC gain, 83.4° phase margin and 7.98 MHz unity-gain frequency.
- 0.0048 % THD for a full-swing 1 kHz sine from 0.05 V to 1.75 V.
- Buffer error below 0.184 mV over the full input range.
- 539 µA supply current.

**Tools:** Cadence Virtuoso, Spectre

## References

[1] R. Hogervorst, J. P. Tero, R. G. H. Eschauzier and J. H. Huijsing, "A compact power-efficient 3 V CMOS rail-to-rail input/output operational amplifier for VLSI cell libraries," *IEEE ISSCC Dig. Tech. Papers*, 1994, pp. 244–245.

[2] M. K. Hati and T. K. Bhattacharyya, "A power efficient and constant-gm 1.8 V CMOS operational transconductance amplifier with rail-to-rail input and output ranges for charge pump in phase-locked loop," *Proc. ICDCS*, 2012.

[3] Y. Zhang, Q. Meng, Z. Wang and S. Chen, "Constant-gm low-power rail-to-rail operational amplifier," *Proc. WCSP*, 2009.

[4] P. G. A. Jespers and B. Murmann, *Systematic Design of Analog CMOS Circuits Using Pre-Computed Lookup Tables*. Cambridge Univ. Press, 2017.
