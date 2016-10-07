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
