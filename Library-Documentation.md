## Sensor Functions

### `hackAIR(int sensor)`
Create a sensor object. Parameters
* `int sensor`: Sensor ID, you should use the appropriate ID for your sensor model. Check `hackair.h`.

### `void begin()`
Initialize the sensor. This will handle pin modes, buses, serial ports and other configuration. Should
be called at the beginning of your sketch.

### `int refresh()`
Check if the sensor has sent any new data. This is mainly used for the digital sensors that sent packages.

### `float readPM25()`
Get the PM-2.5 value. This must be called after `refresh()`.
Supported sensors:
* `SENSOR_DFROBOT`
* `SENSOR_SDS011`

### `float readPM10()`
Get the PM-10 value. This must be called after `refresh()`.
Supported sensors:
* `SENSOR_DFROBOT`
* `SENSOR_SDS011`

### `float readPM01()`
Get the PM-0.1 value. This must be called after `refresh()`.
Supported sensors:
* `SENSOR_DFROBOT`
