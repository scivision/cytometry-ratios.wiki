# Whole Slide Cytometry: Methods and Materials

## Materials: Field normalization
In this test, the uniform fluorescence of the uranyl slide is exploited to normalize measured intensity vs. illumination from each Blue/UV LED.

item | manufacturer | model | cost [USD]
-----|--------------|-------|-----------
Uranyl slide | NIST | SRM 2941 | $3000
Colloidal glass | Schott | [GG 475](http://www.edmundoptics.com/optics/optical-filters/longpass-edge-filters/longpass-glass-color-filters/46057/) | $30

[Inexpensive GG 475 can be used as a substitute](http://onlinelibrary.wiley.com/doi/10.1002/cyto.a.22519/full) for very expensive NIST fluorescence standard.

## Materials: microsphere test
item | manufacturer | model | cost [USD]
-----|--------------|-------|-----------
slides (25x75mm) | VWR Scientific | [16004-422](https://us.vwr.com/store/product/4646174/vwr-vistavision-microscope-slides-plain-and-frosted) | 72 / $35.15
cover clips 1 oz. (22x22mm) | VWR Scientific | [48366-067](https://us.vwr.com/store/product/4645789/vwr-micro-cover-glasses-square-no-1) | 1 oz. / $27.77
microliter pipette | ThermoFisher Scientific | [Kimble Disposable](https://www.fishersci.com/shop/products/kimble-disposable-micro-capillary-pipets-5/p-163209) | 1000 / $320
6 micron cal bead | Polysciences, Inc. | [23519](http://www.polysciences.com/default/flow-check-high-intensity-alignment-grade-particles-600m-yg) | 10 mL / $306
2 micron cal bead | Polysciences, Inc. | [18604](http://www.polysciences.com/default/fluoresbrite-yg-microspheres-calibration-grade-200956m) | 10 mL /  $238


## Methods: England Finder test
![static cytometer test image](https://github.com/scienceopen/cytometry-ratios/raw/master/doc/cam_config.png)

England Finder is marked at 1 mm intervals--eventually need to change camera lens to get a desired 10 mm field-of-view

![static cytometer optical stack](https://www.scivision.co/images/2016/cyto1stopticstack.jpg)

Note that all auto-gain, auto-exposure are disabled for science imaging. In general, possible values for Mono8 (8-bit) are 0..255 and for Mono12 (12-bit) are 0..4095.


Parameter | notional setting 
----------|-----------------
gain | 0
gain auto | OFF
black level | 0
gamma | 1
Pixel format | Mono12
Exposure time | set so that image is not saturated (with room lighting, maybe about 25 ms = 25000 μs)
Exposure auto | OFF

