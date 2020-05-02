# Lantiq XWAY CGU Hardware
This section is mostly deducted from the code and using an educated guess of what makes sense to be implemented.

We have divided this section in the following blocks:


## Clock Generation
We define here as generation the escalation from a chrystal oscillator to higher frequencies via PLL's.

### Oscillator chrystal
The root generation is always a chrystal present on board that can be visually located. For instance, in VR9 we can identify a 36MHz xtal.

Studying [[1]](#References), this seems to be the variety of xtals on the different boards:
#### Danube, Amazon
* 36 MHz
* 35.328 MHz

#### AR9
* 36 MHz
* 35.328 MHz
* 25 MHz

#### VR9, AR10 (possibly)
* 36 MHz (default)
* 6 Mz (changed to 36MHz via CPLD)
* 25 MHz - only for GRX255

## PLL's
There are always 3 PPL's on the board for the main system. Each PLL, from now on named PLL0, PLL1 and PLL2 has its own structure.

The configuration (which frequency to escalate) is loaded during UBOOT to achieve the designed value, which is board dependant.

As a reference, here're the running values for ARV7519RW22, which must be valid for a broad range of VR9 based SoC's
||f_out (MHz)|
|---|---|
|osc|36|
|PLL0|1000|
|PLL1|393.219|
|PLL2|848|

### PLL0
It's an integer-N PLL. It has the peculiarity to have 3 extra outputs called "Phased Shifter", which turns out to be dividers. Therefore, here

We must assume that the hardware is different per each kind.
* PLL0 seems to be the main clock. It has 4 outputs, the pure PLL0 output with the highest frequency of the CGU and 3 *Phase Shifters*, which are fixed dividers. According to the sources, the ratios are as follow:

| output|RATIO (ref. pll0)|
|----|----|
|pll0|1|
|pll0_ps1|1/2|
|pll0_ps2|2/3|
|pll0_ps3|3/5|

* PLL1 is fractional, mainly supporting the GPIO *clkout* set. It also has a programmable divider. As a curiosity, it has some register values (*modulo*) stored in PLL0 register position.

* PLL2 is basically to support PPE unit.

This is the register layout as far as we know. Sometimes the sources are contradictory, giving different functions for the same register bit. However, the *ifxmips_clk.c* (see [here][1], [here][2] or [here][3]) series are quite consistent with the following definition that we must take as true for AR9, AR10 and VR9. The only source that differs is *clk-xway.c*[here][6], maybe because this is defining Danube SoC.

| BIT | PLL0        | PLL1          | PLL2      |
|-----|-------------|---------------|-----------|
| 0   | ENABLE      | ENABLE        | ENABLE    |
| 1   | LOCKED      | LOCKED        | LOCKED    |
| 2   | CFG_PLL_M   | CFG_PLL_M     | CFG_PLL_M |
| 3   | CFG_PLL_M   | CFG_PLL_M     | CFG_PLL_M |
| 4   | CFG_PLL_M   | CFG_PLL_M     | CFG_PLL_M |
| 5   | CFG_PLL_M   | CFG_PLL_M     | CFG_PLL_M |
| 6   | CFG_PLL_N   | CFG_PLL_N     | CFG_PLL_N |
| 7   | CFG_PLL_N   | CFG_PLL_N     | CFG_PLL_N |
| 8   | CFG_PLL_N   | CFG_PLL_N     | CFG_PLL_N |
| 9   | CFG_PLL_N   | CFG_PLL_N     | CFG_PLL_N |
| 10  | CFG_PLL_N   | CFG_PLL_N     | CFG_PLL_N |
| 11  | CFG_PLL_N   | CFG_PLL_N     | CFG_PLL_N |
| 12  | CFG_PLL_N   | CFG_PLL_N     | CFG_PLL_N |
| 13  | CFG_PLL_N   | CFG_PLL_D     | CFG_PLL_N |
| 14  |             | CFG_PLL_D     |           |
| 15  |             | CFG_PLL_D     |           |
| 16  |             | CFG_PLL_D     |           |
| 17  |             | CFG_PLL_K     |           |
| 18  |             | CFG_PLL_K     |           |
| 19  |             | CFG_PLL_K     |           |
| 20  | PS1_EN      | CFG_PLL_K     | PLL1_K_LO |
| 21  | PS2_EN      | CFG_PLL_K     | PLL1_K_LO |
| 22  | PLL1_FMOD_S | CFG_PLL_K     | PLL1_K_LO |
| 23  | PLL1_FMOD_S | CFG_PLL_K     | PLL1_K_LO |
| 24  |             | CFG_PLL_K     | PLL1_K_LO |
| 25  |             | CFG_PLL_K     | PLL1_K_LO |
| 26  |             | CFG_PLL_K     | PLL1_K_LO |
| 27  |             | CFG_FRAC      | PLL1_K_LO |
| 28  |             | CFG_DSMSEL    | PLL1_K_LO |
| 29  |             | CFG_CTEN      | PLL1_K_LO |
| 30  | BYPASS      | BYPASS        | BYPASS    |
| 31  |             | PHASE_DIVIDER |           |

* ENABLE. If PLL is activated.
* LOCKED. If PLL has reached stability (locked)
* CFG_PLL_M. Definition of the M value, denominator coefficient
* CFG_PLL_N. Definition of the N value, numerator integer coefficient
* CFGP_PLL_K. Definition of the numerator fraction coefficient
* CFG_PLL_D. Unknown. Maybe a divider
* CFG_FRAC. If enable, the PLL_K values are defined and used
* CFG_DSMSEL. Activates the Delta Sigma Modulator for fractional PLL
* CFG_CTEN. Unknown.
* BYPASS. If enable, the PLL will output the oscillator/input frequency
* PHASE_DIVIDER. If enable, pulls information from PLL0 stored in PLL1_FMOD_S as it is needed for modulo calculations
* PS1_EN & PS2_EN. Phase Shifter Enable. These are fractional divider of the PLL0 freq_out by ratios x1/2, x2/3. PS3 is always activated with ratio x5/3 as we can't find any register related.
* PLL1_FMOD_S. This is a PLL1 value stored in PLL0 (!). This value is needed when PHASE_DIVIDER is activated.
* PLL1_K_LO. Unknown


[1]: https://github.com/uwehermann/easybox-904-lte-firmware/blob/master/package/infineon-utilities/feeds/ifx_feeds_uboot/open_uboot/patches/