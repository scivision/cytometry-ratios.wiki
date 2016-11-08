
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

1. Haploid *P. falciparum* infects an RBC--at any stage of RBC lifecycle.
2. after a couple division cycles of *P. falciparum*, the RBC outer wall becomes sticky. 
3. RBC sticks to a capillary wall, restricting blood flow, particularly in the human brain. 
4. after 32 divisions of falciparum, the RBC bursts, releasing the falciparum to infect more RBC and multiply again. 
5. the human is gravely injured or dies from [brain hypoxia](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3056312/) due to clogged capillaries (sticky RBC blocking blood flow) 
6. in case of pregnant mother, complications (loss of fetus, perhaps mother's life as well) due to brain hypoxia and placenta capillary blockage.

For practical purposes, *P. falciparum* has the highest A-T DNA percentage of any human-borne illness, a factor in point of care diagnosis with our instrument.

Other common disease reference AT %:  E. coli 50%, Staph 70%, TB or pneumonia 30 %

Key parameters:

* human blood 5M RBCs/μL (dependent on age, gender, etc.)
* human blood 5K-10K WBCs/μL

Poisson determined that if there is 1 parasite per μl, then the microscopist needs to look at 3 μl of blood to have >99% chance of detecting a parasite.
In reality, in a lab under best conditions, a human can detect 12 parasites / μL of blood.
Under less ideal conditions, a human may need 100-200 parasites / uL of blood to detect it.

Many people want to use PCR to find malaria--but it's complicated, requires reagents, operator skill.

## Absorption measurment
Hemozoin stays in blood for weeks, and other non-malaria parasites make hemozoin e.g. some worms.
Thus red absorption is not enough to say if it's malaria, but it can be used to help confirm malaria diagnosis from other quantitative measures--specifically AT %
Malaria eat hemoglobin and excrete hemozoin, which is birefrigent and paramagnetic.

Absorption measurement looks outside region of RBC.
Hemoglobin absorbs blue-violet light; historically exploited as mask to eliminate RBC from CBC measurement to count white cells. 

* Hemoglobin absorption drops off around 630 nm -- RBC are transparent at 660
* Hemozoin absorption drops off around 660 nm, much more than hemoglobin.

## more biology
** NOTE: all numbers in this section should be verified, copied from rapidly scribbled notes.**

* 23-27 Million base pairs malaria, 1 genome.
* WBC 6 million
* NRBC 5 billion pairs
* RBC may have a little RNA fragments, certainly not 6 billion base pairs
* 32 genomes max in falciparum.  
* 800-900 megabases max falicparum.  
* 5 gigabases fully nucleated red cell
* So falciparum in any case is distinguishable

* Fully nucleated RBC only in bone marrow normally
* Malaria patients or anemic patients can have partial nucleus
* Sometimes within range as faliciparum base pairs, but probably not
* Smallest human chromosome is 3x falciparum base pairs

How to generate new RBC:
Hemopoatic progenitor cell (stem cells) have diploid dna, lots of RNA, stem cell reproduces itself.
Splits into new stem cell and future RBC.

RBC needs to make hemoglobin to usefully carry oxygen---makes ribosomal RNA and hemoglobal RNA, needs to hold peptide.

Nucleated red cell: lots of ribosomal RNA, transfer RNA, messenger RNA, and own nucleus. 
Then it spits out nucleus, stops making RNA

RBC has 100000 ribosomes and within 3 days dissolves those and they’re cleaned out