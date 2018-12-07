Welcome to the RPi-Jukebox-RFID wiki!

# Installation

* [ ] Install [Raspbian Stretch](http://www.raspberrypi.org/downloads/raspian/) on MicroSD-Card (here: 8 GB)
local IP: 192.168.xxx.31
* [ ] [Phoniebox Classic:](https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/INSTALL-stretch)
> `cd; rm stretch-install-*; wget https://raw.githubusercontent.com/MiczFlor/RPi-Jukebox-RFID/master/scripts/installscripts/stretch-install-default.sh; chmod +x stretch-install-default.sh; ./stretch-install-default.sh`
* [ ] `sudo iwconfig wlan0 power off`
* [ ] Activate SSH via `sudo raspi-config`:
> Select _Interface Options_ and then _SSH Enable/Disable remote command line..._ to enable the remote access.

* [ ] `sudo apt-get update`
* [ ] `sudo apt-get install apt-transport-https samba samba-common-bin python-dev python-pip gcc
 linux-headers-4.9 lighttpd php7.0-common php7.0-cgi php7.0 php7.0-fpm at mpd mpc mpg123 git ffmpeg python-mutagen`

* [ ] `sudo smbpasswd -a pi`
user     : pi
password : raspberry
* [ ] apt-cache search linux-headers-
--> sudo apt-get install linux-headers-4.9 (Highest linux-headers-#)

* stooded process at **lighttpd: web server for web app**


