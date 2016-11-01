The Open Source Cytometry project initial prototype is a slide-based static fluorescence cytometer using whole slide 1:1 imaging and polychromatic sequenced LED stimulus. 
Multiple characteristics of whole blood are evaluated for a $1 point-of-care field test for falciparum malaria.
The sensitivity of our field test shall be sensitive enough to assist in eradication of malaria (sensitive to very low levels of falciparum malaria in peripheral blood samples).

![Malaria-mosquito life cycle diagram](https://www.scripps.edu/newsandviews/e_20021007/Mosquito_cycle.jpg)
[*credit: Scripps Research Institute*](https://www.scripps.edu/newsandviews/e_20021007/malaria.html)

During their maturation, erythrocytes (red blood cells) eject their organelles, including their nucleus and hence their DNA. 
Nucleated red blood cells for post-neo-nates are associated with [poor outcomes](https://ccforum.biomedcentral.com/articles/10.1186/cc5932), nonetheless our machine can distinguish between human DNA, chronic malaria and promptly fatal malaria.
Malaria are also eukaryotic and we exploit the distinctively high A-T percentage of *P. falciparum* with a pair of dyes selected to reveal the A-T percentage in a quantitative fashion.

## Block diagram
Current CBC devices in US cost $10-50K, and are the size of microwave oven. 
They require due care and don't tolerate shocks and humidity.

For our point-of-care $1 per-test device intended for deployment in very rural and isolated areas, we want a lunchbox size point of care device.
That is, the patient receives a result on the spot.

This instrument design was inspired in part by the work of [Wittrup et al](https://www.ncbi.nlm.nih.gov/pubmed/7924689) for 1:1 imagery for static cytometry.
Inexpensive sCMOS technology and single-board computer with GPIO are key enabling technologies for this project.

![block diagram](https://www.scivision.co/images/2016/cyto_block.svg)
*Open source cytometry conceptual block diagram*


## Malaria types of interest for this project

* Plasmodium falciparum - [fatal within as little as 24 hours of symptom onset](http://www.who.int/ith/diseases/malaria/en/). 81% A-T
* P. vivax: 60% A-T
* P. ovale
* P. malariae

Human: human 60% A-T

## Original Open-Source Cytometry Proposal

Open-source/open-hardware development teams have successfully tackled important world problems and have stimulated large corporations to go open source as well--for example, [NightScout](http://www.nightscout.info/) for diabetes.
Over the past few years, we have sought to develop a point-of-care platform for cell analyses that can be built, used and maintained in resource-poor countries to count and classify blood cells and to detect and identify pathogens such as the parasites that cause malaria, which alone causes hundreds of thousands of deaths per year but which can easily be cured in days if diagnosed promptly.
The bacteria that cause tuberculosis are another organism that this instrument may be used to detect and discriminate.

In affluent countries, blood cell analysis instruments use flow cytometry, a complex and expensive technology that needs highly trained operators and substantial infrastructure.
Based on extensive experience developing such apparatus, we have partially prototyped a much smaller, simpler, and cheaper [field-rugged instrument](http://onlinelibrary.wiley.com/doi/10.1002/cyto.a.20903/pdf) that can make the same proven measurements.
The prototype open-source cytometry unit combines:

* sub-$500 scientific-grade camera (typical smartphone chips lack quantitative characteristics)
* inexpensive lenses and filters
* pulsed high-power UV and blue LEDs
* low-power green and red LEDs
* embedded microcomputer for control, analysis, and the user interface.

UI choices include an onboard hotspot/webpage, reducing risks of built-in screens getting broken and enabling medical staff to get data directly on smartphones or tablets.
The instrument, however, would be able to operate without an Internet connection.
It should be able to be built for less than US$2,000 and run sustainably from solar cells and rechargeable batteries.
The hardware/software platform developed would be immediately openly disclosed so that it could be built and used by clinicians and researchers  from components widely available abroad.
The range of applications extend beyond public health, e.g., to environmental and food science.

## How it works
The device works by pulsing LEDs of known duration, spectrum and intensity onto a microscope slide with a dyed blood sample.
The dye bonds to particular DNA pairs present in human cells and parasitic organisms also in the blood.
Knowing the relative ratios of DNA pairs in benign vs. adverse organisms in blood, one can for example estimate likelihood of having a promptly fatal malaria case (~72 hours) or malaria that can be treated less emergently.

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
