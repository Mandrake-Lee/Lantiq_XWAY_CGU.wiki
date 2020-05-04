# Lantiq XWAY CGU

## Introduction
Lantiq/Intel hasn't released the datasheet for his family of XWAY Soc's, hence every effort to port to modern Linux some especific features is always based in guesses and inverse engineering of the leftovers of code.

**CGU stands for Clock Generation Unit** and we believe that contains all pll's, dividers, etc needed to rule the system, from CPU, DDR until USB, PCIe or simple GPIO's acting as clocks.

As a complement to the CGU, there's the PMU (Power Management Unit), which gates on/off the different clock signals prior to any consumer.

Last not least, the PCIe subsystem has its own PLL although no real technical information is available.

_Please note the term Lantiq XWAY is somehow ambiguous as it cover many generations of SoC's, with significant differences from one to the other_

## Goal
The purpose of this repository is to document the clock system as found or guessed out from the scattered sources available.

In this sense, we document not just Lantiq CGU (which is a very especific region), but everything related to the clock system as PMU or PCIe.

## Table of contents
### [Hardware](https://github.com/Mandrake-Lee/Lantiq_XWAY_CGU/wiki/Lantiq-XWAY-CGU-Hardware)
### Schematics
1. [Lantiq VR9 CGU](https://github.com/Mandrake-Lee/Lantiq_XWAY_CGU/blob/master/VR9_CGU_v0_20200503.pdf)

### [Memory regions](https://github.com/Mandrake-Lee/Lantiq_XWAY_CGU/wiki/Lantiq-XWAY-CGU-Memory-Regions)

## References
