Having fun with _nodeMCU_ from a programmers perspective.

The following assumptions apply:
* you are using a Debian based Linux distribution

# General preparations
## Add your user account to the _dialout_ group
Interacting with _nodeMCU_ requires that your user account has access to the serial ports. 
This is allowed if your account is member of the _dialout_ group. Check this with:
```bash
$ id -Gn rick
rick adm cdrom sudo dip plugdev lpadmin sambashare libvirtd
```
In the above case, _dialout_ is not listed, hence the _rick_ is not yet able to use any communication port, yet. 
Grant an account rights my adding it to the _dialout_ group:
```bash
$ sudo usermod -a -G dialout rick
```
From now on (in a new shell) user _rick_ will be able to use any serial port, e.g. the first USB serial port: _/dev/USB0_.

# Getting things up and running with Arduino IDE


If you are on Windows or MAC you are on our own here (sorry). Besides running LUA with the ESPlorer IDE (sic), I am tempted to describe at a later date how you can program your ESP32 as a variant of an Arduino device with a 'Sketch'. For now, only LUA. 

[[Resetting the device]]

[[Flashing firmware]]

[[Communicate using the serial port]]

[[Running the ESPlorer IDE]]

[[Programming with ESPlorer]]

# Other stuff

[[Some handy things to know about the run-time environment]]

[[Your first program: Blinky]]

[[Running standalone (init.lua)]]

[[Using WiFi]]

[[Using 1-Wire devices]]

[[Using I2S]]


[[Limitations of ESP32]]