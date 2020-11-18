## Flowchart

At the startup the ESP32 will start its own wifi, anyone with the password can connects to it and set the parameters using a webapp as dashboard. When the Traffic light is activated from the dashboard the esp32 will connect to the wifi and start communicating with Keepy, reading the data that are on the tangle. ESP32 is a 2 core micro-controller, therefore it is possible to execute two tasks in parallel like controlling a traffic light and reading data from the tangle.

![Flowchart](https://github.com/elRaulito/Iotraffic-hackaton/blob/main/images/Flowcharts/Iotraffic.png)

