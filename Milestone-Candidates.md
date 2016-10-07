Feel free to edit.

## Test data

1. Need to get calibration data working with LEDs (precisely timed exposure with each LED)
2. Measure with beads and LEDs to test preliminary algorithm

## Algorithm

1. Establish algorithm/math needed to distinguish falciparum from less harmful strains and non-infected blood.

## Camera SDK

1. choose language team is comfortable with, a popular language please. Ease of development for global audience >> performance. 
2. For field focusing, should we start by just assuming in this unlikely event the end user can use SSH+VNC+Pylon?
3. Have to fire camera via trigger in sufficiently tight synchronization with LEDs. How to connect trigger wire to camera?

## Software

1. Trigger camera and LED at same time, perhaps with PWM of LED. Would 3 GPIO pins (one per LED) also connected to a 3-input OR (for camera trigger) work? Could this help avoid need for external microcontroller and synchronizing pin pairs manually? How to control duration with sufficient accuracy (can we trust software exposure setting). 
2. does camera trigger act as a leading edge trigger (exposed for programmed duration) or as active high (expose for as long as pin is high). Vis #1.

## LED + power supply

1. Is there a way to integrate onto LED assembly via screws/connector in an easy to repair way?
2. Smaller heatsink might be adequate, do we really need 1/2 hour continuous operation at 100% output?
3. how to mount diffuser & filter (see example in loaned parts)

## Lens hardware

1. current mounting is a bit fidgety. Perhaps it's OK for now, but as other parts of the system are established, consider how to make more robust mount
2. how to exclude outside light? Is this lens:filter:lens arrangement the best choice vis LED illumination, or is a dichroic a better overall choice or ... ?

## Field diagnostics / UI

1. establish what user inputs are needed (on/off, start/stop)
2. establish what user outputs are needed (fail/OK, need calibration, temperature out of range, ready, processsing)
3. how to communicate with user who may not speak English -- are icons currently though to be the best universal language? Does this drive having a low/medium-resolution LCD built-in instead of a two/four-line alphanumeric display?

