## Programming connection

Press the reset button on the board before flashing the program.

Set the output voltage of FTDI232 to 3V3

| ESP32-CAM GPIO| FTDI232 |
| ------------- | ------------- |
| 3V3           | VCC           |
| GND           | GND           |
| V0R           | TX           |
| V0T           | RX           |
| IO0 with GND   |  --          |

Connecting IO0 to GND will set the boot mode in programming.
V0R is the UART RX pin of esp32, it is connected to UART TX pin of FTDI232
V0T is the UART TX pin of esp32, it is connected to UART RX pin of FTDI232

![programming](https://github.com/elRaulito/Iotraffic-hackaton/blob/main/images/AI/programming.jpg)



## Running mode connection

To run the program it is possible to disconnect UART connections, for debug purposes these should be used.

| ESP32-CAM GPIO| FTDI232 |
| ------------- | ------------- |
| 3V3           | VCC           |
| GND           | GND           |

![running](https://github.com/elRaulito/Iotraffic-hackaton/blob/main/images/AI/working.jpg)
