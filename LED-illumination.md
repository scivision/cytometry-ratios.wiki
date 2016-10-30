## LED illumination

1. use cheap diffuser to take out led array pattern 
2. Use simple color glass filters on LED to absorb long-wavelength spillover spectrum without worrying about collimation 
3. aspheric LED lens to illuminate just area of interest, to not waste power:  8mm x 8mm square will also work for 96 well plate which has 6mm diameter wells


The LEDs can't be on too long as the dyes will bleach in a few seconds, making the measurements useless.
Expected exposures on the order of 1 second.
Consider that LEDs don't instantaneously turn on and off, as part of an illumination error factor.
Dyes for our purposes nearly instantly go to full fluorescence.

High power LED chip manufacturers include:

* [LumiLEDs](http://www.lumileds.com/products/color-leds)
* [Luminus](http://www.luminus.com/)
* [LED Engin](http://www.ledengin.com/)

Note that it's very important to get the LED on a star MCPCB so that you can physically mount the LED simply. 
If you just get the bare LED you'll need to do a lot of design and need special tools to properly mount the LED.

## LED wavelength
LED excitation [nm] | measure fluorescence | LED Engin | Luminus
--------------------|----------------------|-----------|--------
365 (UV)    | green-yellow | [LZ1-10UV00](http://www.mouser.com/ds/2/228/LZ1-00UV00-257812.pdf) | [SST-10UV](http://www.luminus.com/products/Luminus_SST-10UV_Datasheet.pdf)
470 (dental blue)  | green-yellow | [LZ1-10DB00](http://www.ledengin.com/files/products/LZ1/LZ1-00DB00.pdf) | [SST-10-B](http://www.luminus.com/products/Luminus_SST10-B_Datasheet.pdf)
660 (deep red)   | absorption | [LZ1-10R202](http://www.mouser.com/ds/2/228/LZ1-00R202-775776.pdf) | [SST-10-DR](http://www.luminus.com/products/Luminus_SST10-DR_Datasheet.pdf)
560 (yellow-green) | verify this is needed  | |

Note:

* finite width of LED spectrum: might choose an LED with peak emission wavelength slightly off of our desired wavelength for procurement convenience.
* red absorption measurement: pigment absorbs more in infected cells
* FIXME might use 700 nm instead of 660 nm for absorption 


![Typical LED module](https://scivision.co/images/2016/ledengin.jpg)


![LED on perhaps larger heatsink than necessary. Note thermal paste and power wiring](https://scivision.co/images/2016/led_heatsink.jpg)


### LED Diffusers
To help increase uniformity of LED illumination, inexpensive diffusers are used.
The LEDs are constructed in rows and columns--diffusers help blend away this illumination structure.

Light pipes might be helpful if vertical clearance is too small.

![led lens](https://scivision.co/images/2016/led_collector.jpg)

## LED power supply
With the Luminus LEDs, we previously built LDO constant current power supplies providing up to 1 Amp using the OnSemi [CAT4101 PWM switch mode regulator](http://www.onsemi.com/PowerSolutions/product.do?id=CAT4101).
Note the LEDs are on for short bursts with long rest periods.
Notice this chip has capability to set fixed coarse current on `RSET` pin and fine current control via `EN/PWM` pin, which can also be used to turn LED on/off.
A 4.5 V supply (e.g. 3 [D cells](http://data.energizer.com/PDFs/e95.pdf)) is enough for full Luminus SST-10 LED output.

We can also finely adjust via software control LED intensity via constant current power supply (e.g. PWM switch mode) to keep within the dynamic range of the chip.

![CAT4101 circuit](https://scivision.co/images/2016/led_driver.jpg)