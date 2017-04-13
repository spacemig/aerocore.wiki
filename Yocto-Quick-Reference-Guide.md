# Overview

The Duovero on the Aerocore uses the Yocto system Poky 1.6 (Daisy)
check the gumstix packages https://packages.gumstix.com/

Poky uses **smart** as the package manager (software installer) 

Here are some example commands 

    $ smart update
    $ smart channel --show
    $ smart channel --add https://packages.gumstix.com/daisy
    $ smart install packagegroup-core-sdk #for gcc/g++
    $ smart channel --disable url0-duovero
    $ smart channel --remove url0-duovero

Resources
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


# 2. Setup Wifi

for
Poky (Yocto Project Reference Distro) 1.7.2 duovero (dizzy)

     $ vim /etc/wpa_supplicant/wpa_supplicant-wlan0.conf # add your credentials
     $ systemctl enable systemd-networkd
     $ reboot

the wifi should work now

other commands for debugging wifi issues

    $ iw dev wlan0 scan
    $ dmesg | grep wifi
    $ ip link show wlan0

resources
* http://gumstix.8.x6.nabble.com/Cannot-bring-up-WiFi-with-Gumstix-Overo-td4969765.html
* http://www.gumstix.org/software-development/how-to/252-bring-up-wifi-on-a-yocto-project-image.html 
* https://wiki.archlinux.org/index.php/Wireless_network_configuration 






# Synchronize date/time (NTPD)

To update the date and time on the duovero

    $ ntpdate -u pool.ntp.org

Activate the NTP service at boot:

    $ systemctl enable ntpd

Start the NTP service:

    $ systemctl start ntpd

The NTP configuration is in the /etc/ntp.conf file.

     $ systemctl stop ntpd
     $ ntpdate 0.north-america.pool.ntp.org # or pool.ntp.org
     $ systemctl start ntpd


# Install Eigen3

    $ smart install eigen

it's installed in
    /usr/include/eigen3/

compile a program with Eigen3

    $g++ -std=c++11 -I/usr/include/eigen3 testeigen.cpp -o testeigen


# SSH/SFTP

Install SSH

     $smart install openssh-sftp

Install SFTP server (for sending files over Qt creator)

     $smart install openssh-sftp-server

GDB server

     $ smart install gdbserver

config the SSH server (SFTP)

    $ vim /etc/ssh/sshd_config
    comment line 68 (remote PAM mode)
    # UsePAM yes

to debug SFTP

    $sftp -v root@192.168.x.x

install binutils (for readelf, etc.)
    $  smart install binutils



# 3. Install packages (/usr/bin)

First update the system packages list
    
     $ smart update

Add the dizzy package list

    $ smart channel --add https://packages.gumstix.com/dizzy #add dizzy-overo, dizzy-all, dizzy-armhf

install gcc/g++

    $ smart install packagegroup-core-sdk 

this took 15 hours to complete (it would probably be better to get this directly installed on the sd card using the yocto project instead)

example

     $smart install openssh-sftp

make
 
     $smart install make

GCC + symlinks

     $smart install gcc g++ gcc-symlinks g++-symlinks

this installs the programs by default in /usr/bin/arm-poky-linux-gnueabi-g++ so to make the symlinks work must install the symlinks also

try to install all the symlinks you may need

* binutils-symlinks
* cpp-symlinks
* gcc-symlinks
* g++-symlinks
