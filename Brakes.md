
## OSCC Board
This wiki assumes you are familiar with everything detailed on the [OSCC Wiki](https://github.com/PolySync/oscc/wiki/Hardware-Throttle)

## BOM
[All Board BOMS](https://docs.google.com/spreadsheets/d/17XYKf66g3194c76FXC2jgOLxLVx6NxTcLJDDG6sa3j4/edit#gid=120139621)

## Cable harness
Ballenger motorsports again, with these connectors:
* [Brake Receptacle](https://www.bmotorsports.com/shop/product_info.php/products_id/4294)
* [Brake Mating Pins](https://www.bmotorsports.com/shop/product_info.php/products_id/3303)

Ballenger is still working on getting a mating connector for the brakes - so for now im just using the correct pins and have inserted pins in the factory receptacle in order to be able to use it. 

![Brake Y connector hack](https://github.com/frk2/opencaret/blob/gh-pages/img/Brakematinghack.jpg)

Brake pinout is as follows given by this friendly kiatechinfo schematic:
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