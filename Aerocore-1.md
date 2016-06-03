The Aerocore 1 was initially sold in 2014? but since then discontinued. It is superseded by the [aerocore 2 for overo](https://store.gumstix.com/aerocore-2-for-overo.html), [aerocore 2 for duovero](https://store.gumstix.com/aerocore-2-for-duovero.html) and more recently the [aerocore 250](https://store.gumstix.com/expansion/overo-expansion/ac250.html) for 250 mm class multirotors.

# Input Power
The input power is 5.5V - 27V according to the [aerocore 1 schematic, sheet 2](https://pubs.gumstix.com/boards/AEROCORE/AEROCORE_1/BRD40024.pdf). 

Important Note: this power information is not clear from the aerocore 1 documentation. Please refer to this [gumstix mailinglist thread](http://gumstix.8.x6.nabble.com/Aerocore-2-complains-about-low-power-mode-td4970491.html) for more info.

# Console 
Use the J8 connector as the USB Console. This has 4 serial ports: 
* JTAG, 
* M4 Console, 
* DuoVero Console
* not used

| FTDI Port  | Linux Device Name | Windows Device Name | Purpose           | Baud Rate | 
| ---------- | ----------------- | ------------------- | --------------    | --------- | 
| A          | ttyUSB0           | COM5                | Cortex-M4 JTAG    | NA        | 
| B          | ttyUSB1           | COM6                | DuoVero Console   | 115200n8  | 
| C          | ttyUSB2           | COM7                | Cortex-M4 Console | 115200n8  | 
| D          |                   | COM8                | Not used          | NA        | 

![Aerocore 1 connectors](https://raw.githubusercontent.com/spacemig/aerocore/master/images/aerocore1/aerocore1-headers.JPG)  

on **Windows** you'll get 4 COM ports show up on your device manager. 

![](https://raw.githubusercontent.com/spacemig/aerocore/master/images/aerocore1/windows-com-ports.JPG)

Use [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) to connect to the serial ports. 
To get the console of the Cortex-M4 use COM7 (or whatever is the 3rd COM port that shows up on the device manager). Press the "return" key a few times to see the console input command as shown in the picture.

![](https://raw.githubusercontent.com/spacemig/aerocore/master/images/aerocore1/windows-console-cortex-m4.JPG)

# Typical setup to fly with the aerocore

Attach the Overo or DuoVero COM to the AeroCore (you'll also have to create the SD card if you don't have one. I'm using Yocto Poky 1.6). Transmit MAVLink data via WiFi to a computer running QGroundControl. The UART-Bridge that connects the M4 to DuoVero is on the UART2 on the DuoVero (/dev/ttyO1). For more information check [here](http://gumstix.8.x6.nabble.com/Gumstix-Duovero-UART-usage-td4970497.html)

On the duovero you can check if you have incoming mavlink data from the M4 (the mavlink stream should be started automatically when the M4 is booted, but some old firmware might not do that)
```
screen /dev/ttyO1 115200
```
notice that /dev/ttyO1 is with a capital 'o' (ohh) not '0' (zero)

to stop screen type crtl+a+\

If you don't see anything on the console it means that the  mavlink stream is not active. Go to the M4 console and type: 
```
mavlink start -d /dev/ttyS2 -b 115200
```

go back to the duovero console and use "screen" to check if you have some incoming data.

To automatically relay the mavlink information to your computer running QGroundControl (QGC) use the mavlink-socket program setup with the IP of your computer running QGC. One other program equivalent to QGC is Mission Planner. Example:
```
mavlink-socket 192.168.152.200 /dev/ttyO1 115200
```

after installing mavlink-socket 
```
smart install mavlink-socket
```
it will actually run as a regular daemon to relay the information to your computer. To change the default IP address go to /etc/mavlink-socket.conf

on the M4 check if mavlink is working 
```
top
```
you should get a list of programs currently running.