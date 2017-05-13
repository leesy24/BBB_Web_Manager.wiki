1. Add eth0 alias interface at the end of interfaces file
``` 
~$ sudo vi /etc/network/interfaces
auto eth0:0
iface eth0:0 inet static
    address 10.0.10.0
    netmask 255.255.0.0
```

2. Add eth0 alias interface to NetworkInterfaceBlacklist of connman config file
```
~$ sudo vi /etc/connman/main.conf
NetworkInterfaceBlacklist=SoftAp0,usb0,usb1,eth0:0
```

3. reboot
```
~$ sudo reboot
```

4. Check eth0 alias interface added
```
~$ ifconfig eth0:0
eth0:0    Link encap:Ethernet  HWaddr 6c:ec:eb:5c:c3:e2  
          inet addr:10.0.10.0  Bcast:10.0.255.255  Mask:255.255.0.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          Interrupt:173 
~$ ip addr show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 6c:ec:eb:5c:c3:e2 brd ff:ff:ff:ff:ff:ff
    inet 10.0.10.0/16 brd 10.0.255.255 scope global eth0:1
       valid_lft forever preferred_lft forever
    inet 192.168.10.20/24 brd 192.168.10.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::6eec:ebff:fe5c:c3e2/64 scope link 
       valid_lft forever preferred_lft forever
~$ route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
default         192.168.10.1    0.0.0.0         UG    0      0        0 eth0
10.0.0.0        *               255.255.0.0     U     0      0        0 eth0
...
```