ref.: https://unix.stackexchange.com/questions/306276/make-systemd-stop-starting-unwanted-wpa-supplicant-service

ref.: https://askubuntu.com/questions/49416/prevent-stop-wpa-supplicant-from-starting

```
sudo systemctl disable dbus.service
sudo systemctl disable dbus.socket
```