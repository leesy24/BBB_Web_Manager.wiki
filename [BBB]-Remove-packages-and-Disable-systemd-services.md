```
sudo apt-get purge connman*
sudo apt-get purge at
sudo apt-get purge bluetooth* bluez*
sudo apt-get purge avahi*
sudo apt-get purge lightdm
sudo apt-get purge apache2*
sudo apt-get purge hdparm
sudo apt-get purge hostapd
sudo apt-get purge haveged
sudo apt-get purge ppp 
sudo apt-get purge alsa-utils 
sudo apt-get purge wpasupplicant 
sudo apt-get purge bb-wl18xx-firmware 
sudo apt-get purge bonescript bone101 c9-core-installer bb-node-red-installer 
sudo apt-get purge libasound2 libasound2-data 
sudo apt-get purge libgraphite2-3 
sudo apt-get purge keyboard-configuration 
sudo apt-get purge ti-wlconf 
sudo apt-get purge libcpufreq0 cpufrequtils 
sudo apt-get purge libegl1-mesa
sudo apt-get purge libglu1-mesa
sudo apt-get purge libglapi-mesa
sudo apt-get purge xserver-common 
sudo apt-get purge libx11.*
sudo apt-get purge libqt.*
sudo apt-get purge x11*
sudo apt-get purge  x11-common 
sudo apt-get purge  xbitmaps 
sudo apt-get purge xkb-data 
sudo apt-get purge xorg-docs-core 
```

```
sudo systemctl disable apache2.service
sudo systemctl disable hdparm.service
sudo systemctl disable lightdm.service
sudo systemctl disable hostapd.service
sudo systemctl disable bb-wl18xx-bluetooth.service
sudo systemctl disable bb-wl18xx-wlan0.service
sudo systemctl disable cloud9.socket
sudo systemctl disable bonescript.socket
sudo systemctl disable node-red.socket
sudo systemctl disable bonescript-autorun.service
sudo systemctl disable systemd-timesyncd.service
sudo systemctl disable haveged.service
sudo systemctl disable pppd-dns.service
sudo systemctl mask alsa-restore.service
sudo systemctl mask wpa_supplicant.service
```

sudo systemctl disable graphical.target

sudo systemctl disable systemd-random-seed.service

sudo systemctl disable sound.target

