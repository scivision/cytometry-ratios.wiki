For the EC463/464 team, I would like to keep power source (solar panels, crank generator, etc.) outside scope.
We do however want to have a single power jack to power the whole system.

* all the LEDs here are in the 3-4.5 volt range -- within LDO constant current range from 5V input
* [Raspberry Pi 3 max power < 5 Watts](http://raspi.tv/2016/how-much-power-does-raspberry-pi3b-use-how-fast-is-it-compared-to-pi2b)

This possibly means a [single $10 5V 2.5A microUSB adapter](https://www.amazon.com/CanaKit-Raspberry-Supply-Adapter-Charger/dp/B00MARDJZ4) could power the entire cytometer via a microUSB jack.

## wide voltage range power input
We will already have a single microUSB jack powering the entire system. 
But users will have a variety of power sources. 
So the microUSB jack can have a circuit added allowing 5-20V input.
Qualcomm Quickcharge does this voltage range over microUSB, but we can use a chip like National LM22670 (there are many chips offering this functionality) to allow 5V-24V or higher input at 3 Amps.

Note that maximum voltage & current of microUSB jack is 20 V, 5 Amps for USB Power jacks, probably limited by creepage (tendency of voltage to arc across material, particularly due to contaminants).

* maximum system module voltage required is 5 volts, fine to use LDO regulator from 6V.
* 6 V is what forklift and telecom lead-acid batteries are, maybe surplus in remote areas, would power for many days
* 6 V is four D-cell batteries or a lantern battery, would run for perhaps 4 hours or so
* 6 V is what some tractors and old cars use
* 12-15V is what comes out of a car's cigarette light jack.
