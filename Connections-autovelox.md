## Programming

| ESP32-CAM GPIO| FTDI232 |
| ------------- | ------------- |
| 3V3           | VCC           |
| GND           | GND           |
| V0R           | TX           |
| V0T           | RX           |
| IO0 with GND   |  --          |

![connection](https://github.com/elRaulito/Iotraffic-hackaton/blob/main/images/AI/programming.jpg?raw=true)

## Running
To use the autovelox connect the ultrasonic sensor and the camera, to the power supply. We will use some resistances to protect the esp32-cam,
the ultrasonic sensor has a 5V voltage range while esp32 has 3.3V, we need to protect esp32 from the echo signal. Before connecting the FTDI232 change the output voltage to 5V.

| ESP32-CAM GPIO| FTDI232 |
| ------------- | ------------- |
| 5V          | VCC           |
| GND           | GND           |

| ESP32-CAM GPIO| HCSR-04 |
| ------------- | ------------- |
| 5V          | VCC           |
| GND           | GND           |
| IO2          | ECHO          |
| IO12           | TRIG           |

![](https://github.com/elRaulito/Iotraffic-hackaton/blob/main/images/Autovelox/autovelox_bb.jpg)

Connect ftdi232 to an USB port and the autovelox will turn on.