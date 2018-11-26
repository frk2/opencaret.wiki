
## Overview
Above all the three modules of Drive By Wire system, Throttle is the easiest way to implement. We suggest you to implement the throttle first before you'll move on to the next step (steering, brake, shift, blinkers, horn, etc).



## OSCC
This wiki assumes you are familiar with everything detailed on the [OSCC Wiki](https://github.com/PolySync/oscc/wiki/Hardware-Throttle)

## BOM
[All Board BOMS](https://docs.google.com/spreadsheets/d/17XYKf66g3194c76FXC2jgOLxLVx6NxTcLJDDG6sa3j4/edit#gid=0)

## Cable harness
The folks at ballenger motorsports are super nice and hooked me up with amazing cables and pins. The one to use for throttle (Plug + mating connector) are:

* [APS Receptacle](https://www.bmotorsports.com/shop/product_info.php/products_id/3438)
* [APS Plug](https://www.bmotorsports.com/shop/product_info.php/products_id/3442)

Don't forget to pickup some 18Ga wiring from those guys as well. You can have them mix and match colors so you can produce a nice color coded Y cable.

For some reason the OSCC wiki is currently being overhauled so this crucial image is no longer visible - but you can dig it out by cloning the wiki. You can also get these schematics by paying kiatechinfo. Your APS pinout looks like this:

![APS Pinout](https://raw.githubusercontent.com/wiki/PolySync/oscc/images/throttle_module/aps_wiring.png)

The Y-Connector you make needs to look like this:

![Y connector](https://raw.githubusercontent.com/wiki/PolySync/oscc/images/throttle_module/throttle_diagram.png)

Note: On my 2016 Kia Soul EV the color of the wiring no longer matches, but the pinout is the same.

## Bench testing
The accelerator pedal is very easy to simply remove from the car. I would recommend you do this since its super simple to bench test this one pedal and get used to how things are.

![Bench testing the throttle](https://raw.githubusercontent.com/frk2/opencaret/gh-pages/img/ThrottleY.jpg)

Heres the tricky part when trying to test this setup: The APS needs a 5V source to operate. The OSCC boards have a voltage regulator which provides the arduino 5v (from 12v). The simplest way to get this while sharing GND with your throttle board is to solder a wire to the 5V pinout on the arduino pin header. Use this and the GND on the phoenix connectors to feed in power to the 4 pins of the APS. Connect the other 2 pins to throttle. There are two separate high and low voltage pins make sure you connect them correctly (and remember the color coding on the OSCC wiki diagrams is incorrect for atleast some cars!)

Attach this board to your favorite Can to USB convertor. You should immediately start seeing Throttle reports. See [Can Control](https://github.com/frk2/opencaret/wiki/Control-Can)

If you haven't already, using joystick commander you should be able to send a 'enable' message and turn the throttle board on. You should hear the relay's audibly click and the red LED next to the relay come on. If this happens GREAT SUCCESS! 

If you are still uncertain about connecting a board to your car's throttle system like I was you can make sure the voltages on the output side match roughly the values from the APS. As you press on right trigger on your controller, you'll see both the output signals to rise. 

## Deployment
If the bench test works theres no reason why it wont work in your car! The car's ECU will provide 5V and you must tap 12v from the cigarette lighter or the OBD2 connector so that ground is shared. Using a separate battery to power your OSCC boards WILL NOT WORK!. Find a safe place and test it out! 

