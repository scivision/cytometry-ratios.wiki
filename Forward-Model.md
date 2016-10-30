
Greg has [worked on implementing](https://github.com/scienceopen/cytometry-ratios/blob/master/fakeImage.py):

* Ellipse contour of illumination due to off-axis LEDs
* Poisson sensor noise
* Poisson signal
* slide will fluoresce at UV--calibrate from this maybe, background subtract.  (What about for dental blue light?)

## Parisitology

*P. falciparum* can burden as much as 10% of RBC before becoming fatal. 
We would like to detect on the order of 1 to 100 *P. falciparum* organisms per μL of blood. 
As a reference, a well-trained human can detect 100-200 malaria / μL of blood.

A key human mortality mechanism of *P. falciparum* is:

1. *P. falciparum* infects an RBC
2. after a couple division cycles of *P. falciparum*, the RBC outer wall becomes sticky. 
3. RBC sticks to a capillary wall, restricting blood flow, particularly in the human brain. 
4. after 32 divisions of falciparum, the RBC bursts, releasing the falciparum to infect more RBC and multiply again. 
5. the human is gravely injured or dies from [brain hypoxia](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3056312/) due to clogged capillaries (sticky RBC blocking blood flow) 
6. in case of pregnant mother, complications (loss of fetus, perhaps mother's life as well) due to brain hypoxia and placenta capillary blockage.

For practical purposes, *P. falciparum* has the highest A-T DNA percentage of any human-borne illness, a factor in point of care diagnosis with our instrument.

Other common disease reference AT %:  E. coli 50%, Staph 70%, TB or pneumonia 30 %
