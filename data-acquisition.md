### Data Acquisition
Assume 1280x1024, 12 bits (16 bits to store) let's say 3 images each.
RAM usage ~ 1280 * 1024 * (16/8) * 3 * 4 ~ 31.5 MB RAM, no sweat.
Most singleboard PCs have 1 GB RAM.
However, note that processing may involve copying the image worst case to double-precision floating point, multiplying RAM used at least by a factor of 5 (keeping original image + float copy).
So RAM isn't expected to be a crisis, but as always one will need to be mindful.
If nothing else, in ARM or lower-end x86, just shuffling bits CPU<-->RAM takes time.

0. peripheral blood draw to slide
1. human inserts slide
2. human verifies slide is in place via built-in small cheap LCD and/or smartphone display
3. human presses button (hardware or smartphone touchscreen) to start acquisition
4. UV LED pulses from above slide, synchronized with camera through long-pass filter, capturing dye fluorescence
5. Blue LED pulses from above slide, synchronized with camera through long-pass filter, capturing dye fluorescence
6. Red LED pulses from below slide for attenuation measurement, synchronized with camera
7. Green LED pulses for reference measurement, synchronized with camera
8. human removes slide upon "slide done" notification--hardware LED/LCD and/or smartphone icon
9. losslessly write all image data to SD card for record keeping and statistics for national/international health agencies.

Note: Cloud processing is *not* a component of this device because it has to work without Internet as a fundamental requirement.