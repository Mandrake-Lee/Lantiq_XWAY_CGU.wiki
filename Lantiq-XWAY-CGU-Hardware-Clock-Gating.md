# Lantiq XWAY CGU Hardware Clock Gating (PMU)
Clock gating is a standard practice to turn-off the working condition of a device and hence to reduce the power consumption.

Lantiq has a dedicated unit for it called PMU which stands for Power Management Unit.

## Gating architecture
We assume that the typical gating cell is something like below:

![Gate cell](https://github.com/Mandrake-Lee/Lantiq_XWAY_CGU/blob/master/Lantiq_clk_gate_example_VR9.PNG)

The input clock signal will only pass the OR gate if a "1" is activated from the register. If this is so, the output signal will copy the input, otherwise will be 0.

Please understand explanation above as an example. We don't know exactly if OR or AND gates are used although that is not relevant.

## Lantiq PMU
Lantiq has a dedicated memory region for the PMU. It has changed over the different generations in terms of 32bit registers used (from 1 to 3) or the enable/disable logic. Details of this and the bits assigned for each elements can be deducted from the sources.

Here's an example (WIP) for VR9:

![Lantiq clock gating (PMU) for VR9](https://github.com/Mandrake-Lee/Lantiq_XWAY_CGU/blob/master/Lantiq_clk_gate_VR9.PNG)

