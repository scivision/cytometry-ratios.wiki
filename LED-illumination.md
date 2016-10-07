## LED illumination
The LEDs can't be on too long as the dyes will bleach in a few seconds, making the measurements useless.
Expected exposures on the order of 1 second.
Consider that LEDs don't instantaneously turn on and off, as part of an illumination error factor.

High power LED chip manufacturers include:

* [LumiLEDs](http://www.lumileds.com/products/color-leds)
* [Luminus](http://www.luminus.com/)
* [LED Engin](http://www.ledengin.com/)

## LED wavelength
LED excitation [nm] | measure fluorescence | example
------------|---------------|---------
366 (UV)    | green-yellow | Luminus [SST-10UV](http://www.luminus.com/products/Luminus_SST-10UV_Datasheet.pdf)
470 (dental blue)  | green-yellow | Luminus [SST-10-B](http://www.luminus.com/products/Luminus_SST10-B_Datasheet.pdf)
660 (deep red)   | absorption | Luminus [SST-10-DR](http://www.luminus.com/products/Luminus_SST10-DR_Datasheet.pdf)
560 (yellow-green) | verify this is needed  |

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

<figure>
<img src="/images/2016/led_collector.jpg" alt="LED light collecting lens" style="width:40%">
<figcaption>LED lens that may not be appropriate due to inability to create collimated lens</figcaption>
</figure>

## LED power supply
With the Luminus LEDs, we previously built LDO constant current power supplies providing up to 1 Amp using the OnSemi [CAT4101 PWM switch mode regulator](http://www.onsemi.com/PowerSolutions/product.do?id=CAT4101).
Note the LEDs are on for short bursts with long rest periods.
Notice this chip has capability to set fixed coarse current on `RSET` pin and fine current control via `EN/PWM` pin, which can also be used to turn LED on/off.
A 4.5 V supply (e.g. 3 [D cells](http://data.energizer.com/PDFs/e95.pdf)) is enough for full Luminus SST-10 LED output.

We can also finely adjust via software control LED intensity via constant current power supply (e.g. PWM switch mode) to keep within the dynamic range of the chip.

![CAT4101 circuit](https://scivision.co/images/2016/led_driver.jpg)