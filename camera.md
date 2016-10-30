## camera interface
[Basler Dart in Python](https://www.scivision.co/basler-camera-pylon-python-api/)

USB is probably the interface we’re looking for (GigE/Firewire/Camera Link cameras are expensive and we are only taking a few images).

We believe hardware triggering may make the project easier. For our purposes, “software trigger” and “free run” not hardware triggered. “External Trigger” virtually always means hardware triggered.

### Example of camera that might be suitable
[Basler Dart daA1280-54um](http://www.baslerweb.com/en/products/cameras/area-scan-cameras/dart/daa1280-54um) USB camera with 12-bit 1/3" CMOS Aptina AR0134 chip.

[Basler Dart datasheet](http://s.baslerweb.com/media/documents/BAS1603_dart_Broschuere_EN_SAP5052_web.pdf)

Basler Dart has a nice imaging chip and broad driver support.

[Linux driver incl. Python](http://www.baslerweb.com/en/products/software/pylon-linux)
Note the driver is for 32/64 bit x86 as well as ARM (Raspberry Pi, Nvidia Jetson, etc.)


## Imaging Chips
Note: we are going to obtain a whole camera, not build a camera from scratch. This information is for reference.

We believe a bit depth >= 10 bit imaging chip is necessary to give sufficient quantitative intensity dynamic range. As a reference, the best COTS scientific cameras are 16-bit. Cell phone imaging chips are virtually all 8-bit chips (or at least their output is 8-bit).

We are more interested in a monochrome chip. “Color” chips are monochrome chips with a fixed Bayer filter array on the chip. This Bayer array becomes an annoyance with reduced sensitivity, uniformity issues, and reduced resolution. Thus it’s probably simpler to use a monochrome imaging chip.

* Aptina/OnSemi AR0134
* e2v EV76C560
* Python 1300
* Sony ICX445

At this time, we avoid building our own camera starting with an imaging chip and FPGA, given all the hidden time-consuming gotcha’s that are so often involved with high-speed tightly-synchronized imaging. 
User-friendly (drivers available for Linux x86 and ARM) cameras are available for under $500 these days.

Note that we don’t care about frame rate (in most other projects, frame rate is one of the most important specs, but we are taking pictures pretty slowly here).

Key imaging chip metrics for this projects include QE (Quantum Efficiency) and e- read noise.

## Some other cameras
[Basler aCA 1300-200um](http://www.baslerweb.com/en/products/cameras/area-scan-cameras/ace/aca1300-200um) uses Python 1300 CMOS chip. 1/2" format.

[Basler aCA 1300-30um](http://www.baslerweb.com/en/products/cameras/area-scan-cameras/ace/aca1300-30um) uses Sony ICX445 CCD chip. 1/3" format.