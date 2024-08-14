# Connect PS4c to ESP32 via bluetooth

To connect two BT devices, they need to go through a pairing process and a part of it, they exchange and remember BT addresses of the other party. So the next time you power devices on, they don't need to pair again.
In BT protocol two devices have different roles: server and client. In our case, PS4c is the server and ESP32 is the client. In terms of pairing only server has to know the client's address, so next time it will allow it to connect.
Currently a pairing process is not implemented, but there is a workaround how to set the address of ESP32 into PS4c so it will be able to connect.

Option 1. Use a program called SixaxisPairTool. It allows to set a BT address into PS4c. You can get/set the address in a file `StaticConfig.h` in the sources.

Option 2. You may pair a PS4c with your phone(or other device), then copy its address and replace in `StaticConfig.h`. Then after you compile and upload it to ESP32, it will carry this address. I tested this method on my old Android phone and it works just fine. The only thing is to make sure, you don't take that device enabled near to where you use PS4c with ESP32 to fly a model. I don't know how PS4c would react if it sees two devices with the same address.