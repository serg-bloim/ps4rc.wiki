It allows to change the configuration like Bluetooth address without recompilation.

## How to enable
PS4RC uses two pins to detect if config mode is enabled, by default pins 26 and 27.
If the pins are connected(closed) when PS4RC starts up, it goes into the configuration mode.

When you start a PS4RC in config mode, it will print `Starting in configuration mode` into the serial terminal.

## How to disable
Simply restart a PS4RC with pins 26 and 27 not connected(not closed).

In this case it will print `Starting in normal mode` into the serial terminal.

## How to change parameters
While in configuration mode, connect a serial terminal on BAUD 115200. You may use an [web serial terminal](https://serial.huhn.me/). And run commands.
Currently the only command currently available is `set`.

Syntax: `set <parameter_name>=<new_value>`

Example input:
```
set bt_address=50:54:4E:50:4E:58
```

And response:
```
Setting 'bt_address': '' -> '50:54:4E:50:4E:58'
```