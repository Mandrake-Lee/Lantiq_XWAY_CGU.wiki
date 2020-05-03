# Lantiq XWAY CGU Hardware Clock Muxers
Once the clock signals are downscaled and ready to be used, there's still a chance to multiplex (switch) between them in order to fit the design intend.

These muxers are controlled via memory registers. The exact details (register, bits and input clock and table of values) can be infered from the sources.

Here's below a typical structure:

![Lantiq mux example (from VR9)](https://github.com/Mandrake-Lee/Lantiq_XWAY_CGU/blob/master/Lantiq_clk_mux_example_VR9.PNG)

We can notice that:
* The register is called CGU_SYS. More in detail, it has 4bit wide (0xF mask) with a 4bit offset (<<4)
* The clock output is single and named cpu_mux
* It has as clock inputs pll0_ps3, pll_ps1, pll1, pll0_ps2_div2, pll0_ps2_div4
* Depending on the value stored in the register, the inputs will be chosen with the following logic:
  |Value | Clock-input|
  |----|----|
  |0|pll0_ps3|
  |1|pll_ps1|
  |2|pll1|
  |3|pll0_ps2_div2|
  |8|pll0_ps2_div4|

There're quite many muxers in the hardware. Here's an excerpt taken from VR9:

![Lantiq clock muxers VR9 (excerpt)](https://github.com/Mandrake-Lee/Lantiq_XWAY_CGU/blob/master/Lantiq_clk_muxer_excerpt_VR9.PNG)