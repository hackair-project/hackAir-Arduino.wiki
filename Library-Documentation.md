## Sensor Functions
To use the following functions you must include header `hackair.h`.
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

## WiFi functions
These functions are only useful to use with the hackAIR WiFi shield. The `hackair_wifi.h` must be included.

### `wifi_begin()`
Prepare the ESP control pins and boot the WiFi module. Should be called as early as possible.

### `wifi_setToken(const String &token)`
Pass the Authorization token to the ESP module. This should be called after the WiFi connection is established
but before trying to set any data.
Parameters:
* `string &token`: The authorization token for the hackAIR platform.

### `wifi_waitForReady()` 
Wait for the WiFi connection to get established. This will block code execution until the ESP module has connected to some AP. If the AP must be configured, this will block until configuration is complete.

### `wifi_clearAPs()`
Remove any saved access points from the ESP memory. After this, the WiFi module will reboot and enter configuration mode.

### `wifi_reset()`
Ask the WiFi module to reset itself.

### `wifi_hardReset()`
Force a WiFi module reset by toggling the RST pin.

### `wifi_powerOff()`
Power down the WiFi module to conserve power.

### `wifi_powerOn()`
Power up the WiFi module.