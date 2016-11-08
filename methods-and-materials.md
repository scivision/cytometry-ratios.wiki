# Whole Slide Cytometry: Methods and Materials

## Materials: Field normalization

item | manufacturer | model | cost [USD]
-----|--------------|-------|-----------
Uranyl slide | | |

## Materials: microsphere test
item | manufacturer | model | cost [USD]
-----|--------------|-------|-----------
slides (25x75mm) | VWR Scientific | 48312-002 |
cover clips 1 oz. (22x22mm) | VWR Scientific | 48366-067 |
microliter pipette | | | 
pipette bulb | | | 
6 micron cal bead | Polysciences, Inc. | 23519 | 
2 micron cal bead | Polysciences, Inc. | 18604 | 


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

