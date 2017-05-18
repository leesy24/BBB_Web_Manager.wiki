https://ubuntuforums.org/showthread.php?t=1259634

You will need to modify the /etc/network/interfaces.
Add the following information. Change the IP address information to meet your needs and save the edits.

```
auto eth0:0
iface eth0:0 inet static
    address 10.0.10.2
    netmask 255.255.0.0

auto eth0:1
iface eth0:1 inet static
    address 192.168.0.2
    netmask 255.255.255.0
```

Now you will need to add a new startup script so that NetworkManager knows about the new IP configuration.

```
sudo vi /etc/NetworkManager/dispatcher.d/eth-alias
```

Add the following code and save it.

```
#!/bin/bash

iface="$1"
shift

action="$1"
shift

if [ "$iface" = "eth0" -a "$action" = "up" ]; then
    /sbin/ifup --force eth0:0
fi
```

Once you finish creating the new script, you will need to make it executable.

```
sudo chmod +x /etc/NetworkManager/dispatcher.d/eth-alias
```

With that action finished, you simply stop the NetworkManager via the icon in the top panel of the desktop. And then restart it. To verify that the configuration took hold, in a terminal window, just type in "ifconfig" and Enter. You should see the eth0 and eth0:0 interfaces listed in the output text.
```
```