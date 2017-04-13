Welcome to the aerocore wiki! Here you will find (some) information to complement the user manuals available for the [aerocore 2 for overo](https://store.gumstix.com/aerocore-2-for-overo.html) or [aerocore 2 for duovero](https://store.gumstix.com/aerocore-2-for-duovero.html). The Aerocore 1 has been discontinued but there will be some info on it as well. Feel free to contribute to this wiki.


# Typical setup to fly with the aerocore

Use an Overo or DuoVero COM attached to the AeroCore. Transmit MAVLink data via WiFi to a laptop running QGroundControl. The UART-Bridge that connects the M4 to DuoVero is on the UART2 on the DuoVero (/dev/ttyO1). For more information check [here](http://gumstix.8.x6.nabble.com/Gumstix-Duovero-UART-usage-td4970497.html)

To check if you have incoming mavlink data from the M4 on the duovero (mavlink stream should be started automatically when the aerocore is booted)
```
screen /dev/ttyO1 115200
```
notice that /dev/ttyO1 is with a capital 'o' (ohh) not '0' (zero)

to stop screen type crtl+a+\

```
mavlink start -d /dev/ttyS2 -b 115200
```

to relay the mavlink information to your computer running QGC use mavlink-socket with the IP of your computer running QGC:
```
mavlink-socket 192.168.152.200 /dev/ttyO1 115200
```

after installing mavlink-socket 
```
smart install mavlink-socket
```
it will actually run as a regular daemon to relay the information to your computer. To change the default IP address go to /etc/mavlink-socket.conf

# Technical Info 
[AeroCore schematics](https://pubs.gumstix.com/boards/AEROCORE/)

# Troubleshooting

## how to use QGroundControl with the Aerocore?
it's possible to use QGroundControl just to monitor the drone when it's connected to the serial console using a USB cable, but how about if the aerocore board is airborne? I think the best would be to open two instances of Mavlink inside the aerocore (one for the gumsitx and another for the Xbee) and use a couple of XBees. I havent tested this.

## can I flash Aerocore 1 with QGroundControl?
no! check this reply from Andrew Smith on the [px4users](https://groups.google.com/d/msg/px4users/mcP55Yn_2rE/Nr0a7PsDzuQJ) forum
"Currently you can't flash the AeroCore using QGroundControl (need to use OpenOCD) but it will communicate to QGroundControl similar to a Pixhawk" on May 2014

## aerocore 2 buzzer won't stop

connect the micro usb cable to the M4 port and use PUTTY or some other program to allow you to connect to the serial port. Once connected to the NUTTX shell type
```
tone_alarm stop
```

check here to hear the sounds and what they mean
http://copter.ardupilot.com/wiki/common-sounds-pixhawkpx4/



references:
- [Aerocore 2 complains about low power mode](http://gumstix.8.x6.nabble.com/Aerocore-2-complains-about-low-power-mode-td4970491.html)

## how to calibrate Spectrum Radio Receiver
- check [here](http://gumstix.8.x6.nabble.com/Calibrate-Radio-with-Aerocore-2-td4970105.html#a4970113)

# other references
- https://groups.google.com/forum/#!forum/px4users
- http://dev.px4.io/index.html (new)
- https://pixhawk.org/dev/start (old)
- http://gumstix.8.x6.nabble.com/
* https://pixhawk.org
* https://groups.google.com/forum/#!forum/px4users 
* https://www.dronecode.org/software/current-projects


Relevant forums threads
* DiyDrones: Gumstix releases PX4-compatible Linux flight controller board http://diydrones.com/profiles/blog/show?id=705844%3ABlogPost%3A1624739&xg_source=activity&page=3#comments
* Px4users: How do I make upload for aerocore?
https://groups.google.com/forum/#!msg/px4users/ILaIWneyB9g/Ttied8cdfm8J 
* Aerocore firmware questions 
https://groups.google.com/forum/#!topic/px4users/DQoLW3rMiUU 
* AeroCore buzzer unstoppable
http://gumstix.8.x6.nabble.com/AeroCore2-td4969629i20.html 

