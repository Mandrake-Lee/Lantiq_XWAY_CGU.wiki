# Lantiq XWAY Memory Regions
These are the dedicated memory areas to control/manage the clock system. Info below has been taken primary from [U-Boot IFX board patches][1]:

## CGU
### DANUBE, AMAZON, AR9

|0xbf103000|0x00|0x04|0x08|0x0c|
|---|---|---|---|---|
|0x00|CGU_BASE|PLL0_CFG|PLL1_CFG|PLL2_CFG|
|0x10|CGU_SYS|CGU_UPDATE|IF_CLK|CGU_OSC_CTRL |
|0x20|CGU_SMD||CGU_CT1SR|CGU_CT2SR|
|0x30|CGU_PCMCR|PCI_CR|CGU_MIPS_PWR_DWN |CLK_MEASURE|

### VR9

|0xbf103000|0x00|0x04|0x08|0x0c|
|---|---|---|---|---|
|0x00|CGU_BASE|PLL0_CFG|PLL1_CFG|CGU_SYS|
|0x10|CGU_CLKFSR|CGU_CLKGSR|CGU_CLKGCR0|CGU_CLKGCR1|
|0x20|CGU_UPDATE|IF_CLK|CGU_DDR|CGU_CT1SR|
|0x30|CGU_CT_KVAL|CGU_PCMCR|PCI_CR|reserved1|
|0x40|GPHY1_CFG|GPHY0_CFG|reserved|reserved|
|0x50|reserved|reserved|reserved|reserved|
|0x60|PLL2_CFG| | | |

* CGU_BASE
* PLL0_CFG. PPL0 configuration register
* PLL1_CFG. PPL1 configuration register
* CGU_SYS. Most read/write operations are done via this register. The structure is as follows:
 
 |BYTES|3-4|1-2|
 |---|---|---|
 |AREA|MASTER|SHADOW|
 |OPERATION|WRITE|READ|
* CGU_CLKFSR. Frequency selector
 
 |BYTES|4|3|2|1|
 |---|---|---|---|---|
 |CONTROL|ETH|ETH|PPE|PPE|
 |AREA|MASTER|SHADOW|MASTER|SHADOW|
 |OPERATION|WRITE|READ|WRITE|READ|
* CGU_CLKGSR. Gate status
* CGU_CLKGCR0. Gate control 0
* CGU_CLKGCR0. Gate control 1
* CGU_UPDATE. Whenever registers are updated, write 0x01 for update
* IF_CLK.
* CGU_DDR. DDR control. Divider?
* CGU_CT1SR. Counter1 status?
* CGU_CT_KVAL. Counter1 K-value
* CGU_PCMCR. PCM control
* PCI_CR. PCI control. Valid rates 60M, 83M, 111M, 133M, 167M, 333M (in Hz).
* GPHY1_CFG
* GPHY0_CFG
* PLL2_CFG. PLL2 configuration register

### AR10

|0xbf103000|0x00|0x04|0x08|0x0c|
|---|---|---|---|---|
|0x00|CGU_BASE|PLL0_CFG|PLL1_CFG|CGU_SYS|
|0x10|CGU_CLKFSR|CGU_CLKGSR|CGU_CLKGCR0|CGU_CLKGCR1|
|0x20|CGU_UPDATE|IF_CLK||CGU_CT1SR|
|0x30|CGU_CT_KVAL|CGU_PCMCR|||
|0x40|EPHY1_CFG|EPHY2_CFG|EPHY0_CFG||

## PMU
PMU is enable/disable by writing specific values on the aimed bit position. The logic of the value changes from generation of PMU; for the "old" one, a "0" will enable a device. The status register will shadow the control register upon success.

Also the architecture is a bit different for newer SoC's as there's an especific register for enabling and a separate one for disabling.

AR9, ASE, DANUBE & VR9
|0xbf102000| Name|Comment|
|---|---|---|
|0x1c|PMU_PWDCR|Power Control #0|
|0x20|PMU_PWDSR|Power Status #0|
|0x24|PMU_PWDCR1|Power Control #1|
|0x20|PMU_PWDSR1|Power Status #1|

AR10 & GRX390
|0xbf102000| Name|Comment|
|---|---|---|
|0x20|PMU_CLK_SR|Power Status #0|
|0x24|PMU_CLK_CR_A|Power Control enable #0|
|0x28|PMU_CLK_CR_B|Power Control disable #0|
|0x30|PMU_CLK_SR1|Power Status #1|
|0x34|PMU_CLK_CR1_A|Power Control enable #1|
|0x38|PMU_CLK_CR1_B|Power Control disable #1|
|0x40|PMU_ANA_SR|Power Status #2|
|0x44|PMU_ANA_CR_A|Power Control enable #2|
|0x48|PMU_ANA_CR_B|Power Control disable #2|

[1]: https://github.com/uwehermann/easybox-904-lte-firmware/blob/master/package/infineon-utilities/feeds/ifx_feeds_uboot/open_uboot/patches/
