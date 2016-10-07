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