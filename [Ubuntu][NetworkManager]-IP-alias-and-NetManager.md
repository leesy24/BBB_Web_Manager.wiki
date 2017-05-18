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
$ sudo vi /etc/NetworkManager/dispatcher.d/eth-alias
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
$ sudo chmod +x /etc/NetworkManager/dispatcher.d/eth-alias
```

With that action finished, you simply restart the NetworkManger via below command.

```
$ sudo service network-manager restart
```

Or, you simply stop the NetworkManager via the icon in the top panel of the desktop. And then restart it.

To verify that the configuration took hold, in a terminal window, just type in "ifconfig" and Enter. You should see the eth0 and eth0:0 and eth0:1 interfaces listed in the output text.

```
$ ifconfig 
eth0      Link encap:Ethernet  HWaddr 00:0c:29:4e:9f:b1  
          inet addr:192.168.10.22  Bcast:192.168.10.255  Mask:255.255.255.0
          inet6 addr: fe80::20c:29ff:fe4e:9fb1/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:386 errors:0 dropped:0 overruns:0 frame:0
          TX packets:400 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:63995 (63.9 KB)  TX bytes:48147 (48.1 KB)

eth0:0    Link encap:Ethernet  HWaddr 00:0c:29:4e:9f:b1  
          inet addr:10.0.10.2  Bcast:10.0.255.255  Mask:255.255.0.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1

eth0:1    Link encap:Ethernet  HWaddr 00:0c:29:4e:9f:b1  
          inet addr:192.168.0.2  Bcast:192.168.0.255  Mask:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
...
```