### Example Setup on Raspberry Pi 3B+ (new Lite install)

* Download Lite 64-bit version for 3B+
* Uncompress xz image
* Flash to SD card with balenaEtcher
* Place SD card in RPi and turn on

#### at First Boot
  * Pick Keyboard: other/English(US)
  * Enter New Username (ntt)
  * Enter Password
  * Confirm Password
  * reboot and login as ntt

#### sudo raspi-config
  * Select 1 System Options, S1 Wireless Lan, enter country, ssid, pw
  * reboot and login as ntt

#### sudo raspi-config
  * Select 1 System Options, S5 Boot/Auto Login, B2 Console Autologin
  * Select 6 Advanced Options, A1 Expand Filesystem
  * Exit/Reboot Now
  * login as ntt
  * sudo apt install mpv
  * (coffee break)

#### Note:
  * RPi Lite does NOT come with any audio daemon!
  * sudo apt install pulseaudio
  * sudo raspi-config
  * select 6 Advanced Settings / Audio config / select PulseAudio
  * sudo reboot
  * sudo raspi-config
  * select System Settings / Audio / select HDMI
  * reboot and login as ntt

#### finish RPi setup
  * sudo apt update
  * sudo apt upgrade
  * (more coffee)
  * shutdown -h now
  * remove SD card and mount on desktop

#### (on desktop) within /home/ntt folder on SD card
  * go to the "rootfs" partition of the SD card
  * copy ntt.py to /home/ntt
  * make directory "music" in /home/ntt (mkdir music)
  * copy up to 9 music folders (and sub-folders) under new music directory
  * copy intro song to /home/ntt (rename intro.mp3 or edit ntt.ini later)

#### Note:
  * I made my RPi screen very small by editing the boot options manually
  * go to the "bootfs" partition of the SD card
  * edit the cmdline.txt file
  * add the following to the end of your boot string
```
 video=HDMI-A-1:640x480M@60
```

#### continue SD setup on desktop
  * unmount the SD card and remove
  * place in RPi and turn on

#### back on RPi
  * login as ntt
  * make executable with "chmod +x ntt.py" (to start using ./ntt.py) or
  * python3 ntt.py
  * allow ntt.py to create configuration file
  * python3 ntt.py
