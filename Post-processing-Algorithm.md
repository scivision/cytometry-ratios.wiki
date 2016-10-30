## Algorithm notes

We anticipate data collecting (imaging sequence) to take about 5 seconds.
Image post-processing on the order of 30 seconds.
Would like per-patient slide cycle to be of order 15 minutes (draw blood, stain, put on slide, image, process).
Time to differential diagnosis--not yet specified, within the cycle time would be great but let's discuss.

Imagine long line at refugee camp clinic with potentially fatal disease spreading--don't want differential diagnosis to take too long!

## Post-processing

1. read lossless image files
2. detect cells in image, label them in sequence. Fluorescent images tell where nucleic acids are, hence where to measure absorption as well.
3. compute integrated cell intensity by summing for each wavelength at each cell
4. compute AT/(AT+GC) intensity ratios for each labeled nucleus--are any near 80% AT, maybe it's *P. falciparum*
5. to help confirm possible *P. falciparum*, use 660nm absorption to confirm presence of hemozoin, excreted from malaria organisms after ingesting hemoglobin.
6. output statistical likelihood of "bad/good" for relevant diseases.

Cells are ~ 10 micrometer radius.

### Intensity calibration algorithm

Candidates for calibration include:

* uranium glass -- UV and blue fluorescence -- spatially uniform fluorescence for calibration
* drop of dye with cover slip, intentionally bleach with LED, let it diffuse back, now uniform fluorescence.

Key point: need to get spatial non-uniformity of entire optical system from excitation through filter and each pixel's response for tight 1% intensity calibration.
Past 10% error, intensity ratio data is not as useful.

Illuminated slide from above essentially guarantees non-uniform illumination due to angle.
This can be calibrated out with uniform fluorescent test target.

Howard believes 3-4% intensity error is feasible with this hardware setup.