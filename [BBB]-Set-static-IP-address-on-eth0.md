Ref.:
 * https://groups.google.com/forum/#!category-topic/beagleboard/yfNwIk_dWlg
 * http://derekmolloy.ie/set-ip-address-to-be-static-on-the-beaglebone-black/
 
You need to set static IP address on eth0 through ConnMan which is a network manager that is installed on the Debian Jessie images.
Any settings you have in /etc/network/interfaces is overridden by ConnMan.

Follow below steps.

1. Connect working Ethernet cable on LAN port
* Check Pulse Sensor(PS) power on and direct connect Ethernet cable to BBB.

2. Get ConnMan service name
```
~$ connmanctl services
*AO Wired                ethernet_6ceceb5cc3e2_cable
```
* if you can't see "ethernet_xxx_cable", please check step 1.

3. Set static IP through ConnMan
* usage:
```
sudo connmanctl config <service> --ipv4 manual <ip_addr> <netmask> <gateway> --nameservers <dns_server>
```
```
~$ sudo connmanctl config ethernet_6ceceb5cc3e2_cable --ipv4 manual 10.0.10.0 255.255.0.0
```

4. Check eth0 configurations
```
~$ ifconfig eth0

~$ ip addr show dev eth0
```

End
 
*** TIP ***
You can back to dhcp IP with below command.
```
~$ sudo connmanctl config ethernet_6ceceb5cc3e2_cable --ipv4 dhcp
```