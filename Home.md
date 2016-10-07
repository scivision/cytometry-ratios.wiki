## Working code base

[Intensity Ratio code](https://github.com/scienceopen/cytometry-ratios) – demos finding cells and summing over the cell pixels in order to take intensity ratios. This is a post-processor, it does not control any hardware.

[Raspberry Pi NoIR raw Bayer image acquisition](https://github.com/scienceopen/raspberrypi_raw_camera) – this code helped us see that cameras such as Pi NoIR have great difficulty maintaining the ~ 1% intensity stability needed for quantitative cell image ratios re: stained slides.

## Working specifications
If something is frustrating, let's discuss. 
There are more guidelines the sponsors thought of offhand.

item  | spec | tolerance
------|------|----------
camera | absolute intensity | +/- 1 %
camera bit depth | at least 10 bits | 
camera connectivity | something common/easy e.g. USB | 
PC RAM | at least 1 GB | 
PC storage | swappable SD (or micro SD) supporting at least 32 GB. Onboard SSD/eMMC >= 2GB strongly encouraged. | 
PC speed | at least Beaglebone Black-like computing power | 
PC OS | free open-source, supports camera drivers (probably implies Debian or Ubuntu) |
software language | free open-source, something not too archaic so that future developers can easily join (e.g. Go, C/C++/C#, Python, etc.) | 
LED illuminators | UV, blue, red as specified in LED section |
LED power supplies | with "enable/PWM" input allowing GPIO on/off and intensity fine-tuning via PWM |


### Ruggedness
While the first gen prototype doesn't need fieldable ruggedness to save team design resources, it should be built with the express goal of ruggedizability and repairability.
