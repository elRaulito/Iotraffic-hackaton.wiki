## Building and flashing the firmware

**To build the firmware it is mandatory to have** [esp-idf 4.0](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html#step-2-get-esp-idf), version above or below could not compile the project.

It is also required [esp32-camera](https://github.com/espressif/esp32-camera) library to compile the project.


After installing it open esp-idf and run the following command in the Autovelox folder

`idf.py all`

Now it it possible to flash the firmware into the board with the command

`idf.py flash`

if it does not detect automatically the COM PORT use the command

`idf.py -p COM1 flash`
