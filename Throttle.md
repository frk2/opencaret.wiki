## Overview
Above all the three modules of Drive By Wire system, Throttle is the easiest way to implement. We suggest you to implement the throttle first before you'll move on to the next step (steering, brake, shift, blinkers, horn, etc).

## Sensor Interface Module

The ETC system can be controlled by removing the accelerator position sensor (APS) input to the ETC microprocessor and injecting spoofed position values. The pedal position sensor uses redundant position sensors that both output analog signals. The full range of sensor position values correlate to the full range of throttle from "closed throttle" to "wide open throttle." By injecting the two spoofed position sensor values the throttle can be controlled.

The Kia ECU implements fault detection on the accelerator pedal position sensor by detecting discontinuities in the analog signals coming from the sensors. If any discontinuities appear the car will go into a fault state, with the symptom of having the mapping of the accelerator pedal greatly reduced. To overcome this the new throttle microprocessor will interpolate between the sensor position values and the spoofed values before sensing spoofed positions.

A relay is used to switch the input of the ETC microprocessor from the stock pedal position sensor and the spoofed positions.

![](https://i.imgur.com/PmUDuiw.jpg)

## Cable harness

* [APS Receptacle](https://www.bmotorsports.com/shop/product_info.php/products_id/3438)
* [APS Plug](https://www.bmotorsports.com/shop/product_info.php/products_id/3442)
* 18G AWG Automotive wiring

## Original APS Schematic on the Soul EV

![](https://i.imgur.com/oFcik6h.jpg)

As you can see that the APS1 and APS2 are connected to the EPCU straight to the Accel pedal position. The Accel Pedal position is already drive-by-wire from stock so it sends a voltage throttle command without any mods. We will try to spoof this signal with the throttle module.

* Layout of APS Pinout can be followed below:

![APS Pinout](https://raw.githubusercontent.com/wiki/PolySync/oscc/images/throttle_module/aps_wiring.png)

## Installing the throttle

* Step 1 Locate the Accel Pedal Position Sensor

![](https://i.imgur.com/8A9mCzC.jpg)


* Step 2 Disconnect the Pedal Position Sensor and Connect the Throttle cabling

Follow the diagram below for the connection

![Y connector](https://raw.githubusercontent.com/wiki/PolySync/oscc/images/throttle_module/throttle_diagram.png)

Keep in mind the APS2 is SIG HIGH and APS1 is SIG LO. The throttle harness should not follow and match the color coding scheme on the throttle diagram. The pinouts stay the same as follow.

![](https://i.imgur.com/EaV0Me2.jpg)

* Step 3

* Step 4


## Bench testing
The accelerator pedal is very easy to simply remove from the car. I would recommend you do this since its super simple to bench test this one pedal and get used to how things are.

![Bench testing the throttle](https://raw.githubusercontent.com/frk2/opencaret/gh-pages/img/ThrottleY.jpg)

Heres the tricky part when trying to test this setup: The APS needs a 5V source to operate. The OSCC boards have a voltage regulator which provides the arduino 5v (from 12v). The simplest way to get this while sharing GND with your throttle board is to solder a wire to the 5V pinout on the arduino pin header. Use this and the GND on the phoenix connectors to feed in power to the 4 pins of the APS. Connect the other 2 pins to throttle. There are two separate high and low voltage pins make sure you connect them correctly (and remember the color coding on the OSCC wiki diagrams is incorrect for atleast some cars!)

Attach this board to your favorite Can to USB convertor. You should immediately start seeing Throttle reports. See [Can Control](https://github.com/frk2/opencaret/wiki/Control-Can)

If you haven't already, using joystick commander you should be able to send a 'enable' message and turn the throttle board on. You should hear the relay's audibly click and the red LED next to the relay come on. If this happens GREAT SUCCESS! 

If you are still uncertain about connecting a board to your car's throttle system like I was you can make sure the voltages on the output side match roughly the values from the APS. As you press on right trigger on your controller, you'll see both the output signals to rise. 

## Deployment
If the bench test works theres no reason why it wont work in your car! The car's ECU will provide 5V and you must tap 12v from the cigarette lighter or the OBD2 connector so that ground is shared. Using a separate battery to power your OSCC boards WILL NOT WORK!. Find a safe place and test it out! 

