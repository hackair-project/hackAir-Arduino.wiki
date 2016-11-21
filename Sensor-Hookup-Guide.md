Below you can find information on how to connect the supported sensors to the Arduino.

### DFRobot PM2.5
This sensor communicates serially with the Arduino, you only have to use pins 7 and 8.
* [Information](https://www.dfrobot.com/wiki/index.php/PM2.5_laser_dust_sensor_SKU:SEN0177)
* [Buy](https://www.dfrobot.com/index.php?route=product/product&product_id=1272)
* Library ID: `SENSOR_DFROBOT`
* Supported functions: `begin()`, `refresh()`, `readPM25()`, `readPM10()`, `readPM01()`

| Sensor pin | Arduino Pin | hackAIR Shield Pin |
| --- | --- | --- |
| TX | 8 | RX |
| RX | 7 | TX |
| 5V | 5V | 5V |
| GND | GND | GND |

### SDS011
This sensor communicates serially with the Arduino, you only have to use pins 7 and 8.
* [Information](http://inovafitness.com/software/SDS011%20laser%20PM2.5%20sensor%20specification-V1.3.pdf)
* Library ID: `SENSOR_SDS011`
* Supported functions: `begin()`, `refresh()`, `readPM25()`, `readPM10()`, `readPM01()`

| Sensor pin | Arduino Pin | hackAIR Shield Pin |
| --- | --- | --- |
| TX | 8 | RX |
| RX | 7 | TX |
| 5V | 5V | 5V |
| GND | GND | GND |