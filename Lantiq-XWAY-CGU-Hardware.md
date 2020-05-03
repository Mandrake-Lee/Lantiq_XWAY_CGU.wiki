# Lantiq XWAY CGU Hardware
This section is mostly deducted from the code and using an educated guess of what makes sense to be implemented.

For a better approach, we have divided the way from the oscillator signal to a end consumer (CPU for instance) in the the following blocks:

![Lantiq clock system block diagram](https://github.com/Mandrake-Lee/Lantiq_XWAY_CGU/blob/master/Lantiq_clk_blocks.PNG)

1. [Clock generation](https://github.com/Mandrake-Lee/Lantiq_XWAY_CGU/wiki/Lantiq-XWAY-CGU-Hardware-Clock-Generation)
1. [Clock dividers](https://github.com/Mandrake-Lee/Lantiq_XWAY_CGU/wiki/Lantiq-XWAY-CGU-Hardware-Clock-Dividers)
1. [Clock muxers](https://github.com/Mandrake-Lee/Lantiq_XWAY_CGU/wiki/Lantiq-XWAY-CGU-Hardware-Clock-Muxers)
1. [Clock gating (PMU)](https://github.com/Mandrake-Lee/Lantiq_XWAY_CGU/wiki/Lantiq-XWAY-CGU-Hardware-Clock-Gating)
1. [Clock consumers](https://github.com/Mandrake-Lee/Lantiq_XWAY_CGU/wiki/Lantiq-XWAY-CGU-Hardware-Clock-Consumers)