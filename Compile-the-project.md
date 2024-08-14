# Compile and upload the firmware(Arduino sketch)

It’s not that complicated as might sound at first. You just need 1 piece of sortware: Arduino IDE. Works well on Windows/Mac/Linux.
1. **Install the Arduino IDE**. https://support.arduino.cc/hc/en-us/articles/360019833020-Download-and-install-Arduino-IDE
2. **Setup support for ESP32 in Arduino IDE**. 
Here's an example on youtube how to do it: https://www.youtube.com/watch?v=Qtux6VETfKY 
Take your time and test your setup by uploading a simple example from Arduino IDE to your board. 
3. **Download the project code**. 
If you know what git is and know how to use, clone this repo and checkout the latest release. Otherwise go to the [url=https://github.com/serg-bloim/ps4rc/releases]Releases[/url] page, download the latest release as an archive and unzip it.
4. **Open the project in Arduino IDE**.
In Arduino IDE go File->Open and select file ps4rc.ino in the directory with source code.
5. Set up the libraries(dependencies).
PS4RC requires a couple of libraries [see below](#libraries-to-install)
The easiest and recommended way to install them is via Arduino IDE’s Library Manager. https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-installing-a-library/
You may notice, it is also possible to install libraries from a ZIP archive. 

6. Build. Once source code and libraries are ready, it’s time to compile and upload the project to the board.


## Libraries to install:
- PS4Controller https://github.com/pablomarquez76/PS4_Controller_Host (v1.0.8)
- EspSoftwareSerial https://github.com/plerup/espsoftwareserial (8.1.0)
- CRC https://github.com/RobTillaart/CRC (1.0.3)

