Feel free to edit.

## Test data

1. DONE: Need to get camera working with LEDs (precisely timed exposure with each LED)
2. Measure with beads and LEDs to test preliminary algorithm

## Algorithm / Software
Establishing algorithm/math needed to distinguish falciparum from less harmful strains and non-infected blood.

1. Measure coefficient of variation with uranyl slide: should be << 10%.  Hopefully 4%.
2. Measure CV with microspheres: 2 um and 6 um
3. test with real slides, overcome issues with noise, range of AT pairs

## Camera SDK

1. using Python: ease of development for global audience >> performance. 
2. Using camera exposure timing instead of strict hardware triggering to start. Acquisition Active pin can be monitored to confirm.
3. For field focusing, should we start by just assuming in this unlikely event the end user can use SSH+VNC+Pylon?

## LED + power supply

1. publish parts list for what was used (Aavid heatsink, et al)

## Lens hardware

1. Consider how to make more robust mount
2. how to exclude outside light? Is this lens:filter:lens arrangement the best choice vis LED illumination, or is a dichroic a better overall choice or ... ?

## Field diagnostics / UI

1. establish what user inputs are needed (on/off, start/stop)
2. establish what user outputs are needed (fail/OK, need calibration, temperature out of range, ready, processsing)
3. how to communicate with user who may not speak English -- are icons currently though to be the best universal language? Does this drive having a low/medium-resolution LCD built-in instead of a two/four-line alphanumeric display?

