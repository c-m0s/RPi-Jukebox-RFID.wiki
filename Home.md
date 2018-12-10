Welcome to the RPi-Jukebox-RFID wiki!
#General

How to rotate the screen on a Raspberry Pi 3

    1 - sudo nano /boot/config.txt.
    2 - move all the way down to the end of the file.
    3 - add the line: display_rotate=3.
    4 - Press ctrl + o to save and ctrl + x to exit the file.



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

* stopped process at **lighttpd: web server for web app**


`pi@raspberrypi:~ $ ls -la /dev/input/by-id/`
`insgesamt 0`
`drwxr-xr-x 2 root root 180 Dez  7 12:33 .`
`drwxr-xr-x 4 root root 240 Dez  7 12:33 ..`
`lrwxrwxrwx 1 root root   9 Dez  7 12:33 usb-413d_2107-event-kbd -> ../event0`
`lrwxrwxrwx 1 root root   9 Dez  7 12:33 usb-413d_2107-if01-event-mouse -> ../eve               nt1`
`lrwxrwxrwx 1 root root   9 Dez  7 12:33 usb-413d_2107-if01-mouse -> ../mouse0`
`lrwxrwxrwx 1 root root   9 Dez  7 12:33 usb-C-Media_Electronics_Inc._USB_PnP_Sou               nd_Device-event-if03 -> ../event2`
`lrwxrwxrwx 1 root root   9 Dez  7 12:33 usb-Lenovo_ThinkPad_Compact_USB_Keyboard               _with_TrackPoint-event-kbd -> ../event3`
`lrwxrwxrwx 1 root root   9 Dez  7 12:33 usb-Lenovo_ThinkPad_Compact_USB_Keyboard               _with_TrackPoint-if01-event-mouse -> ../event4`
`lrwxrwxrwx 1 root root   9 Dez  7 12:33 usb-Lenovo_ThinkPad_Compact_USB_Keyboard               _with_TrackPoint-if01-mouse -> ../mouse1`



* [ ] Autologin after boot
When you start the Phoniebox, it needs to fire up without stalling at the login screen. This can also be configured using the RPi config tool.
Open a terminal to star the RPi configuration tool.
`$ sudo raspi-config`
Select `Boot options` and then `Desktop / CLI`. The option you want to pick is `Console Autologin - Text console, automatically logged in as 'pi' user`.


# RFID-Reader not working:

Fix is here:

https://github.com/MiczFlor/RPi-Jukebox-RFID/issues/231

> 
> 
> Hi,
> I had the problem that my reader was listed twice:
> 
> ```
> python RegisterDevice.py
> Choose the reader from list
> 0 HID 413d:2107
> 1 HID 413d:2107
> 
> >>> from evdev import list_devices
> >>> list_devices()
> ['/dev/input/event1', '/dev/input/event0']
> ```
> 
> The problem was, that only event0 works, but Reader.py chooses event1, because it's the first one in the list with the devices name. So I kind of fixed it by removing the break statement in Reader.py:
> 
> ```
> for device in devices:
>             if device.name == deviceName:
>                 self.dev = device
>                 #break
> ```
> 
> I have no Idea, why the device is listed twice. But now it works and that is fine.

--> Image dieser Version: 2018-12-10.


