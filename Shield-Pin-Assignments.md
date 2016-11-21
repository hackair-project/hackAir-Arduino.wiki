# HackAIR Wiki
## Shield Pin Assignments

| Screw terminal | Arduino Pin | Purpose |
| --- | --- | --- |
| Serial RX | 8 | Software serial for sensors |
| Serial TX | 7 | Software serial for sensors |
| SW_GND | A2 | Switchable ground |
| 5V | 5V | 5V power supply from Arduino board |
| 3V3 | -- | 3.3V power supply from the shield Regulator. Max ~500mA. |
| IO1 | A0 | I/O for sensors |
| IO2 | A1 | I/O for sensors |
| Vf  | -- | Filtered power supply for analog Sharp dust sensors |
| 5V | 5V | 5V power supply from Arduino board |
| GND | GND | Ground connection for sensors |

Additionally, the following pins are used for the WiFi module:

| Arduino Pin | ESP Pin | Description |
| --- | --- | --- |
| 0 - RX | TX | Serial communications with ESP |
| 1 - TX | RX | Serial communications with ESP |
| 2 | RST | Reset for ESP, must be tied LOW to program the Arduino |
| 4 | CS | Chip Select for ESP |