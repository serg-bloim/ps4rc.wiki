# Connect PS4c to ESP32 via bluetooth

To connect two BT devices, they need to go through a pairing process and a part of it, they exchange and remember BT addresses of the other party. So the next time you power devices on, they don't need to pair again.
In BT protocol two devices have different roles: server and client. In our case, PS4c is the server and ESP32 is the client. In terms of pairing only server has to know the client's address, so next time it will allow it to connect.
Currently a pairing process is not implemented, but there is a workaround how to set the address of ESP32 into PS4c so it will be able to connect.

Option 1. Use a program called SixaxisPairTool. It allows to set a BT address into PS4c. You can get/set the address in a file `StaticConfig.h` in the sources.

Option 2. (**Recommended**) You may fool your PS4 controller. If you pair a PS4c with any device like a phone, a tablet or PC, it will remember the address of that device and will allow this address to connect in the future. The important part here is the address, device may be different and we are going to exploit it.

1. Pair the PS4c with your phone(or other device).
2. Find out the BT address of your device and write it down. [Example for Iphone](https://www.youtube.com/watch?v=3Qzb0V_7gJM)
3. Run the PS4RC in configuration mode and change the `bt_address` property. [Follow the instructions here](https://github.com/serg-bloim/ps4rc/wiki/Configuration-mode).
4. Restart PS4RC in normal mode and make sure it prints the correct BT address.
5. On the device where you took the address from, turn Bluetooth off so you don't have interference.
6. Turn on the PS4c and check that it connected to PS4RC module. PS4c should have a colored LED on(some color except white) when it's connected.

