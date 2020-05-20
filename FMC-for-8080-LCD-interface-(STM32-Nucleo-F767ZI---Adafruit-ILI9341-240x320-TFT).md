Setting up my STM32 board's FMC interface gave me quite a bit of trouble, and in my search for support on proper setup it became apparent that the interface is not widely understood, nor is it perfectly documented. Hopefully, this page will serve as a cohesive tutorial for setting up FMC for an 8080 LCD interface, using information I gathered from a wide array of sources.

## The TFT, and the 8080 interface

The exact TFT shield I own is the [Elegoo 2.8" TFT Touchscreen](https://www.elegoo.com/product/elegoo-uno-r3-2-8-inches-tft-touch-screen/), designed for use with Arduino Uno and ATMega boards. The Elegoo distribution page is not terribly well-documented, but [this page](http://www.lcdwiki.com/2.8inch_Arduino_Display) gives some more detail, in particular that the driver IC is the ILI9341 (datasheet [here](https://cdn-shop.adafruit.com/datasheets/ILI9341.pdf)). **Note:** this is the same IC used in the Adafruit 2.8" TFT shield, if that is your device.

![Shield as pictured from LCDWiki](http://www.lcdwiki.com/images/e/e8/MAR2808-037.jpg)

_Shield as pictured from LCDWiki_

![Adafruit version](https://cdn-shop.adafruit.com/1200x900/1651-04.jpg)

_Adafruit version_



The shield has 8 data pins **[D7:D0]**, a chip select pin **CS**, a register select pin **RS**, a read pin **RD**, a write pin **WR**, and a reset pin **RST**. For our purposes, these are the only pins we're concerned with (not including the voltage and GND pins). **Note:** CS, RS, WR, RD, and RST are all active-low, i.e. their OFF state is at positive voltage and to trigger the signals means to pull them to GND.

The way the LCD works is that it reads 8b commands and 8b data from the host board. The "commands" are actually registers, or addresses, and the proceeding data written from the host is interpreted depending on the register. I won't be going into much detail here about how to use the individual ILI9341 registers. The important thing to note is that there are no address lines on the shield, only data lines.

Addresses and data are both set on the data pins **[D7:D0]**. How does the LCD know what is a command vs what is data? That is what the register select **RS** pin is for. When RS is ON, whatever is written to [D7:D0] gets interpreted as a command/address. Inversely, when RS is OFF or pulled low, [D7:D0] gets interpreted as data.