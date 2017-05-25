```
sudo apt-get autoremove lightdm
sudo apt-get autoremove apache2 apache2-bin apache2-data apache2-util 
sudo apt-get autoremove hdparm 
sudo apt-get autoremove hostapd
sudo apt-get autoremove haveged
sudo apt-get autoremove ppp 
sudo apt-get autoremove alsa-utils 
sudo apt-get autoremove wpasupplicant 
sudo apt-get autoremove bb-wl18xx-firmware 
sudo apt-get autoremove bonescript 
sudo apt-get autoremove bone101 
sudo apt-get autoremove c9-core-installer 
sudo apt-get autoremove bb-node-red-installer 
sudo apt-get autoremove libasound2
sudo apt-get autoremove libasound2-data 
sudo apt-get autoremove libgraphite2-3 
sudo apt-get autoremove keyboard-configuration 
sudo apt-get autoremove ti-wlconf 
sudo apt-get autoremove cpufrequtils 
sudo apt-get autoremove libcpufreq0 
sudo apt-get autoremove apache2-utils
sudo apt-get autoremove libegl1-mesa
sudo apt-get autoremove libglu1-mesa
sudo apt-get autoremove libglapi-mesa
sudo apt-get autoremove xserver-common 
sudo apt-get purge libx11.*
sudo apt-get purge libqt.*
sudo apt-get purge x11*
sudo apt-get autoremove x11-common 
sudo apt-get autoremove xbitmaps 
sudo apt-get autoremove xkb-data 
sudo apt-get autoremove xorg-docs-core 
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

