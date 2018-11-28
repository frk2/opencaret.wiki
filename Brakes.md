
## Overview
The brake is going to be your next modification. The brake module for Kia SOUL EV Brake consists of two parts. The first part is the actual PDT and PDF signals spoof and the second part is the brake light switch. Before we proceed with the modification, it is always good to understand the brake mechanism in Kia Soul EV.

## Brake Pedal

![](https://i.imgur.com/oXLA9Qv.gif)

To modify the brake pedal, we will disconnect the Brake pedal stroke sensor (1) and Stop light switch (2). We will spoof the signal between with the brake module.

## Cable harness
Ballenger motorsports again, with these connectors:
* [Brake Receptacle](https://www.bmotorsports.com/shop/product_info.php/products_id/4294)
* [Brake Mating Pins](https://www.bmotorsports.com/shop/product_info.php/products_id/3303)



![Brake Y connector hack](https://github.com/frk2/opencaret/blob/gh-pages/img/Brakematinghack.jpg)

## Brake Pedal Pinout
![Brake PS Pinout](https://github.com/frk2/opencaret/blob/gh-pages/img/BrakePS%20Pinout.png)

Kia schematics number things in a weird way and this **WILL NOT CORRESPOND** with the numbers on your connector. The schematic labels the pins when you are looking at the receptacle from the ecu (a notch is there to guide you).

Using the pin numbering on the connector itself (not kia's) this becomes:
* Pin 1: GND
* Pin 2: GND
* Pin 3: 5V
* Pin 4: SIGA
* Pin 5: 5V
* Pin 6: SIGB

Wire up your Y connector using the brake part of this schematic (had to dig this up on oscc too):
![OSCC EV Schematic](https://raw.githubusercontent.com/wiki/PolySync/oscc/images/system/system_schematic_ev.png)

The color coding for the brake DID match the one on my kia soul, so thats another way to check you have wired everything correctly.

## Bench testing
Brakes are hard to bench test but the theory of operation is principally the same as throttle. I tested this in the car since taking the brake pedal out is quite a bit of work (i tried!). So hook the pedal up to the oscc and provide it 5V and GND using the board and it should come to life. You should be able to use joystick commander to send a 'enable' to the brake and it should click. I then measured the output voltages on the board to make sure they correspond to what the brake pedal outputs. These voltage ranges are documented on the OSCC wiki for reference.

## Deployment
Same as throttle, except now you can actually stop the car! Progress! 😎 