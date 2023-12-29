Here i want to provide a step-by-step introduction to your first own VGA board.
* Buy or build
* How many colors
* Assign GPIOs to VGA and other peripherals
* Calculate resistor values for VGA

### Buy a finished board
The Raspberry foundation has published a board design which has been manufactured and is sold by some dealers, most notably by Pimoroni. This board offers RGB555 video and 2 methods of audio for experimenting, but the SD card is attached in 4 bit parallel mode which i don't plan to implement for lib kilipili (maybe you want?) and it shares pins with the serial port. Overall they wanted just to much for the available pins. But if you don't want to build any own hardware this is the obvious place to start.


### How many colors
The Raspi Pico has no analog outputs. The analog signal for VGA must be mixed from multiple GPIO pins with resistors of different values. The more shades you want the more pins you need. The Raspberry reference board uses RGB555, which means 5 bit per color or 2^5 = 32 shades per color component which is more or less the maximum you can achieve. (RGB565 is the actual maximum). But uses a lot of GPIO pins and requires higher precision resistors for the resistor network to achieve a smooth gradient. On the other side RGB111 with just one pin per color component is the bare minimum. Between these two extrema you can decide.

If you plan to create an emulator of some old hardware then this obviously determins the minimum for your board. Besides that more colors look better but are more work. memory usage increases when you go above 8 bits but mostly only for true color images. I recommend to consider one of the following:

* RGB111 the bare minimum
* RGB222 already 64 colors
* RGB332 uses ram most efficient
* RGB444 already very good looking images
* RGB555 high end solution


### Assign GPIOs to VGA and other peripherals
Next decide on which peripherals you also need. Consider an SD card, a serial port, one or two audio outputs and maybe one or two I²C for WII style game controllers. The USB host port is almost for free, you only need an USB-to-go adapter to attach USB controllers and keyboard. Now count the pins and it surely must be less than 26 because that is the number of GPIOs available on a standard Pico board.

![pico board gpios](https://k1.spdns.de/Develop/Projects/pico/RP2040/RP2040%20GPIO%20Pinout.png)

For VGA you need the color pins plus 2 additional pins for Hsync and Vsync (and 2 more if you want to attach a LCD panel with CLK and D_en), for the SD card you need one SPI block with 4 pins and I²C and serial are 2 pins each. Audio depends on the method to use, PWM and delta-sigma audio need 1 pin per channel while I²S needs 3. The color bits of VGA must come in consecutive order, or, at least they must all fall into the range of one byte (8 bit) or one halfword (16 bit), within that rule gaps are allowed.

### Calculate resistor values for VGA

TODO 



