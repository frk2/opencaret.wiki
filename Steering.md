
## OSCC Board
This wiki assumes you are familiar with everything detailed on the [OSCC Wiki](https://github.com/PolySync/oscc/wiki/Hardware-Throttle)

## BOM
[All Board BOMS](https://docs.google.com/spreadsheets/d/17XYKf66g3194c76FXC2jgOLxLVx6NxTcLJDDG6sa3j4/edit#gid=120139621)

## Cable harness
Ballenger failed me here! The weird connector going into the MDPS (motor driven power steering) ecu is 100% proprietary but one COULD order the other end of the connector which goes into the steering unit/torque sensors. Hwoever the moq for the connector is 1000 pcs - So maybe in the future we can order that connector and save the steering connector harness. Till then, im gonna to show you some factory wireness surgery. Not for the faint of heart! 😄

![Steering wiring spliced](https://raw.githubusercontent.com/frk2/opencaret/gh-pages/img/SteeringYSplicecon.jpg)

The connectors are standard 6-way compact connectors:
* [CONN-100721](https://www.bmotorsports.com/shop/product_info.php/products_id/3212)
* [CONN-100722](https://www.bmotorsports.com/shop/product_info.php/products_id/3215)

The idea is to snip the blue/green wires from the torque motor and make a new connector out of those. I did not snip the 4 power/gnd wires since why snip more than you need to! Its way easier to work on this wiring if you take out the other part from the steering column as well (you'll need to open up the steering cover for this).

Make your Y-connector as follows:
![Steering Y connector](https://raw.githubusercontent.com/wiki/PolySync/oscc/images/steering_module/steering_diagram.png)

## Bench testing
This one is actually impossible to bench test since you can't provide it with power with your Y connector. Also if the ECU does a self test thingy at startup and if it detects something funky (like no connection to torque sensors) it'll fault and shut down the power supply. One must go yolo here and trust the polysync folks 🥇 

## Deployment
The MDPS ECU is super sensitive to weirdness at startup. So if you are still powering your OSCC boards from the cigarette lighter, you'll have to stop doing that and extract power from the OBD2 connector. The cigarette lighter turns on too late and the OSCC boards do this relay self test in the start which really pisses the MDPS ECU off. If you keep trying like I did the ECU would eventually hard fault and then you need to attach a OBD2 code reader to clear it. You can't use a ordinary OBD2 code reader to clear this code and you must buy the GDS Tool from a Hyundai dealer for $5000. 

Just kidding 😆- you can actually use this [Foxwell](https://www.amazon.com/gp/product/B00UJV3EA8/ref=oh_aui_detailpage_o03_s00?ie=UTF8&psc=1) one even though it says it doesn't support your car. Luckily kia hasn't changed the EPS stuff much for a while.

