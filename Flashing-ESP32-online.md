Prior to version 0.2.0 PS4RC required users to install Arduino IDE to compile and upload the code into ESP32. 

And since 0.2.0 it's possible to do it online without a need to install additional software on the computer. In [github release](https://github.com/serg-bloim/ps4rc/releases/latest) you may find a set of 4 binary files like these:
```
ps4rc_0.2.1_sbus_partA_0x1000.bin
ps4rc_0.2.1_sbus_partB_0x8000.bin
ps4rc_0.2.1_sbus_partC_0xE000.bin
ps4rc_0.2.1_sbus_partD_0x10000.bin 
```
```
Notice, how file names contain order(A, B, C, D) as well as address(0x1000, 0x8000, 0xE000, 0x10000) in it.
```

In order to flash them into your ESP32 it needs to:
1. Download the bin files.
2. Connect your devboard to USB port of your computer.
3. Open https://esp.huhn.me/
4. Click Connect.
5. Once connected, you'll see 4 slots for address and file upload button. Select files matching address to filename.
6. Click PROGRAM.
7. After done, restart the devboard. For that either use EN button on the devboard or power off, power on the board.
8. You should see the LED blinking.

After done, you may click [TERMINAL link](https://serial.huhn.me/) on the web-page, which will take you to the Serial Terminal. Connect to your board. Restart the board again and you should see 
```
Starting in normal mode
bt_address = ''
```
It means you flashed the board successfully and may proceed with the [configuration](https://github.com/serg-bloim/ps4rc/wiki/Configuration-mode)