ESP32 exposes a serial port to communicate to a teacher transmitter. By default it uses SBUS and it should work with most of the radios.

The project also supports Spektrum radios with SRXL2 input socket. In order to switch from SBUS to SRXL2, it needs to go to file `StaticConfig.h` and change `#define SERIAL_MODE SBUS` to `#define SERIAL_MODE SRXL`

### Wiring
In order to make ESP32 work with radio, you need to:
- connect GND between radio and ESP32
- provide voltage to ESP32. The devboard should have a voltage regulator, so you can power it anything 5V - 12V. I've only tested 5V.
- Connect Data PIN from ESP32(by default it is PIN 13) to SBUS RX PIN on your radio. Or SRXL DATA PIN if you compiled for SRXL. In all the radios I've seen there may be a serial(UART) port featuring all 3 pins: Vin, GND, RX. Probably, also TX, but we don't use it in the project.