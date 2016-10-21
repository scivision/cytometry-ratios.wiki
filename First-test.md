Never (!) point the LEDs at human eyes, even if you think they're off. The emissions may be invisible and damaging to your eyes.

![first test image](https://github.com/scienceopen/cytometry-ratios/raw/master/doc/cam_config.png)

Is this England Finder marked at 1 mm intervals? 
If so, what do we need to change to get a desired 10 mm field-of-view?

![first test optical stack](https://www.scivision.co/images/2016/cyto1stopticstack.jpg)

Observe a few important parameters. Note that any kind of auto-gain, auto-exposure are not appropriate for science imaging. You need known gains. White balance isn't here because this is a monochrome camera.

Parameter | notional setting 
----------|-----------------
gain | 0
gain auto | OFF
black level | 0
gamma | 1
Pixel format | Mono12
Exposure time | set so that image is not saturated (with room lighting, maybe about 25 ms = 25000 μs)
Exposure auto | OFF

As you mouse over the image, the value to the right of "Mono:" in the status bar tells you the value of the pixel you're hovering the mouse over. Possible values for Mono8 (8-bit) are 0..255 and for Mono12 (12-bit) are 0..4095.
