Οnce you have [assembled your WiFi shield](https://github.com/ee-ttss/hackAIR-Arduino/wiki/Shield-Assemlby) and acquired the sensor of your choice you can begin with programming your Arduino node.

### WiFi Module
If your ESP module is not pre-flashed, you must take care to program it with the correct firmware. A user-friendly flashing method is currently being created, in the meanwhile brave users can manually flash their ESP modules.

### Stack shield on top of the Arduino
Begin by stacking your WiFi shield on top of the Arduino board. Take care not to bend any leads while inserting the shield. The USB connector might prevent the shield from sitting flush on the board, this is not an issue.

### Connect your sensors
Depanding on which sensor you have available, there are different pins that you should use. The [sensor guide](https://github.com/ee-ttss/hackAIR-Arduino/wiki/How-to-connect-sensors) had detailed information for each supported model.

### Prepare the Arduino for programming
To program the Arduino board with your sketch, **you must connect pin 2 with Ground**. This will power off the ESP module and allow the Arduino microcontroller to be re-programmed through the Arduino IDE software. Alternatively, you can remove the shield from your board and insert it again after programming but take care not to bend the pins.

### Download and install the hackAIR library
The latest releases of the hackAIR software library are available [here](https://github.com/ee-ttss/hackAIR-Arduino/releases). Begin by downloading the latest release `.zip` file and then install it by selecting `Sketch > Include Library > Add .ZIP library`. The Arduino IDE will install the library for you and you are ready to go.

### Program the Arduino
A good way to get started is by using the provided example sketches. Select `Open > Libraries > hackAIR` to see the available examples. `SerialRead` will read data from your sensor and send it to your computer through USB so it's a good way to verify is everything works correctly. `SendToServer` will average 60 measurements and then send them through the WiFi module to the hackAIR platform. The sketches are full of comments to help you understand the code.

Remember about the pin 2 jumper if programming your Arduino doesn't work correctly.
