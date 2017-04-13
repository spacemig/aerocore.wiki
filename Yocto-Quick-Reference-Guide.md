The Duovero on the Aerocore uses the Yocto system Poky 1.6 (Daisy)
check the gumstix packages https://packages.gumstix.com/

Poky uses **smart** as the package manager (software installer) 

Here are some example commands 

`$ smart update

$ smart channel --show

$ smart channel --add https://packages.gumstix.com/daisy

$ smart install packagegroup-core-sdk #for gcc/g++

$ smart channel --disable url0-duovero

$ smart channel --remove url0-duovero`


Wifi

for
Poky (Yocto Project Reference Distro) 1.7.2 duovero (dizzy)
1) $ vim /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
2) $ systemctl enable systemd-networkd
3) $ reboot
it should work now

other commands for debugging
$ iw dev wlan0 scan
$ dmesg | grep wifi
$  ip link show wlan0

resources

	* http://gumstix.8.x6.nabble.com/Cannot-bring-up-WiFi-with-Gumstix-Overo-td4969765.html
	* http://www.gumstix.org/software-development/how-to/252-bring-up-wifi-on-a-yocto-project-image.html 
	* https://wiki.archlinux.org/index.php/Wireless_network_configuration 

Eigen3

$ smart install eigen

it's installed in
 ls /usr/include/eigen3/

compile a program
$g++ -std=c++11 -I/usr/include/eigen3 testeigen.cpp -o testeigen


SSH/SFTP
$smart install openssh-sftp

SFTP server (fcr sending files over Qt creator)
$smart install openssh-sftp-server

 
GDB server
$ smart install gdbserver

Install packages (/usr/bin)

example
$smart install openssh-sftp

make
$smart install make

GCC + symlinks
$smart install gcc g++ gcc-symlinks g++-symlinks

this installs the programs by default in /usr/bin/arm-poky-linux-gnueabi-g++ so to make the symlinks work must install the symlinks also

try to install all the symlinks you may need
binutils-symlinks
cpp-symlinks
gcc-symlinks
g++-symlinks



***


2. setup Wifi

for
Poky (Yocto Project Reference Distro) 1.7.2 duovero (dizzy)
1) $ vim /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
2) $ systemctl enable systemd-networkd
3) $ reboot
it should work now

other commands for debugging
$ iw dev wlan0 scan
$ dmesg | grep wifi
$  ip link show wlan0

resources

	* http://gumstix.8.x6.nabble.com/Cannot-bring-up-WiFi-with-Gumstix-Overo-td4969765.html
	* http://www.gumstix.org/software-development/how-to/252-bring-up-wifi-on-a-yocto-project-image.html 
	* https://wiki.archlinux.org/index.php/Wireless_network_configuration 

***

3. add package repositories

$ smart channel --add https://packages.gumstix.com/dizzy
add dizzy-overo, dizzy-all, dizzy-armhf

$ smart update

#for gcc/g++
$ smart install packagegroup-core-sdk 

this took 15 hours to complete (it would probably be better to get this installed using yocto instead)

!! taking too long

install SFTP (maybe just need to install openssh-sftp-server)
$smart install openssh-sftp

SFTP server (for deploying/sending files over Qt creator)
$smart install openssh-sftp-server

config the SSH server (SFTP)
$ vim /etc/ssh/sshd_config

comment line 68 (remote PAM mode)
# UsePAM yes

to debug
$sftp -v root@192.168.152.171

$  smart install binutils

for readelf, etc.
