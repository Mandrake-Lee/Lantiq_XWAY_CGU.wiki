# Lantiq XWAY Memory Regions
These are the dedicated memory areas to control/manage the clock system. Info below has been taken primarly from [U-Boot IFX board patches][1]:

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

[1]: https://github.com/uwehermann/easybox-904-lte-firmware/blob/master/package/infineon-utilities/feeds/ifx_feeds_uboot/open_uboot/patches/
