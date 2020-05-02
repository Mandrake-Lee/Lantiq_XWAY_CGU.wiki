# Lantiq XWAY CGU Hardware
This section is mostly deducted from the code and using an educated guess.

## Clock Generation
We define here as generation the multiplication via PLL's of the root source of the clock signal, which is always a chrystal.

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

[1]: https://github.com/uwehermann/easybox-904-lte-firmware/blob/master/package/infineon-utilities/feeds/ifx_feeds_uboot/open_uboot/patches/