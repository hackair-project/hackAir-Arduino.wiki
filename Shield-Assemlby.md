[[ images/assembly/00-finished.jpg ]]

This article will guide you through the assembly of the hackAIR WiFi Arduino Shield. If you are not familiar with soldering, we suggest following [this](https://learn.adafruit.com/adafruit-guide-excellent-soldering) guide to get started quickly.

### 1. Identify the components

[[ images/assembly/01-bom.jpg ]]

Begin by checking the parts list and identifying your components.

| Mark | Part | Description |
| ---  | ---  | --- |
| A | WiFi Shield PCB | The shield PCB, you can either make this yourself using the schematic from the repository or order from a manufacturer. PCBs are also available from [OSHPark](https://oshpark.com/shared_projects/0MF7hVlR). |
| B & C | WiFi Module | You will need one ESP WiFi module. The shield is compatible with ESP-01, ESP-12 and ESP-12E modules with at least 512K of flash. You need only one, the shield just has space for both sizes. |
| D | SN74LVC245 | This IC shifts down the 5V voltages used by the Arduino to the 3.3V used by the WiFi module. |
| E | Screw terminals | You need a two-port, a three-port and a five-port screw terminal. You can combine a two-port with a three-port to create a five-port. These are optional if you prefer pins or soldering wires |
| F | LD1117-3V3 | A 3.3V voltage regulator for the WiFi module and sensors. |
| G | ZVN4206A | N-Channel MOSFET for turning off sensor power. |
| H | Capacitors | The shield requires a variety of capacitors, look at section 6. |
| I | Resistors | You will need one `150Ω` and one `1kΩ`. |

You should note that not all capacitors look the same so you might have different components. [This](https://learn.sparkfun.com/tutorials/capacitors) is an excellent tutorial to learn the basics about capacitors and how to identify them. You should also power up your soldering iron now so it heats up.

### 2. Solder resistors

[[ images/assembly/02-resistor-R2.jpg ]]

After waiting a couple of minutes for the iron to reach max temperature you can begin by soldering the resistors R1 and R2. Put the resistors through the board and bend their leads slightly so they don't fall off while you are soldering them.

| Reference   | Value | Colors |
| --- | ---   | --- |
| R1  | 150 Ω | Brown - Green - Brown - Gold |
| R2  | 1 kΩ  | Brown - Black - Black - Brown - Gold |

[[ images/assembly/02-resistor-R1.jpg ]]
[[ images/assembly/02-resistor-solder.jpg ]]

### 3. Solder the WiFi Module

[[ images/assembly/03-esp-hand.jpg ]]

You should either have an ESP-01 module or an ESP-12 module. Functionally they are identical but they have different footprints therefore are soldered at different places. *You should solder only one module!* For both modules, the antenna should be to the right of the board.

[[ images/assembly/03-esp-ready.jpg ]]

### 4. Solder the IC socket

[[ images/assembly/04-ic-solder.jpg ]]

Now can now solder the IC socket next to the WiFi module. If you have trouble holding it in place, you can use some paper tape. After soldering it, insert the level shifting IC into the socket. Be careful, the notch must face upwards (pin 1).

[[ images/assembly/04-ic-ready.jpg ]]

### 5. Solder the screw terminals

[[ images/assembly/05-screw.jpg ]]

Place and solder the screw terminals to the board. Depanding on the parts you buy, you might have to combine a 2-port screw terminal with a 3-port one to create a 5-port. Since these parts have fat leads and a lot of metal make sure you apply sufficient heat with the soldering iron.

### 6. Solder the capacitors

[[ images/assembly/06-cap-elec.jpg ]]

You should now solder the capacitors, be careful because they are seven of them and they are of different values. Electrolytic capacitors have markings indicating their polarity, make sure these marking match the ones on the PCB. [Electrolytic capacitors don't like it when they are connected backwards](https://www.youtube.com/watch?v=sW0a9d_vWoc).

| Reference | Value |
| ---       | ---   |
| C1        | 220μF |
| C2        | 10μF  |
| C3        | 10nF  | 
| C4        | 100nF |
| C5        | 10μF  |
| C6        | 10nF  |
| C7        | 100nF |

[[ images/assembly/06-cap-ready.jpg ]]

### 7. Sensor pin headers

[[ images/assembly/07-pins-cut.jpg ]]

Next to the screw terminals there are pin headers for connecting sensors. They are electrically identical so if you don't plan on using them, you can skip this step. Use male or female headers accoarding to your preferences.

[[ images/assembly/07-pins-ready.jpg ]]

### 8. Voltage regulator

[[ images/assembly/09-ready.jpg ]]

Soldering the voltage regulator might be tricky since it's a large part and it might not be easy to position it correctly. Take care that the metal tab faces the WiFi module.

### 9. Arduino Shield headers

Finally, you can solder the shield headers. These are tricky to position straight, make sure they are not at a big angle because then the shield wouldn't fit on top of the Arduino board.

### 10. Isolate the Arduino USB connector

The pins from the screw terminals might touch the USB port of the Arduino board and short. This can be potentially dangerous so make sure you isolate the top of the USB port. A piece of electrical tape will do just fine.

### 11. Program your node

The shield is now complete and should be ready to use. Make a last inspection to make sure there aren't any accidental solder bridges and then proceed to the next [guide](https://github.com/ee-ttss/hackAIR-Arduino/wiki/Create-a-node-with-the-WiFi-shield) to program your node.
