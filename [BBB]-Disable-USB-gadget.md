### 1. Modify /opt/scripts/boot/am335x_evm.sh

```
$ sudo vi /opt/scripts/boot/am335x_evm.sh
...
unset usb0 usb1
# Add this line
unset dnsmasq_usb0_usb1
...
compare_major="4"
compare_minor="4"

# Comment out below lines
#if [ "${kernel_major}" -lt "${compare_major}" ] ; then
#        use_old_g_multi
#elif [ "${kernel_major}" -eq "${compare_major}" ] ; then
#        if [ "${kernel_minor}" -lt "${compare_minor}" ] ; then
#                use_old_g_multi
#        else
#                use_libcomposite
#        fi
#else
#        use_libcomposite
#fi

```

### 2. Modify /etc/network/interfaces

```
$ sudo vi /etc/network/interfaces
...
# Comment out below lines
#iface usb0 inet static
#    address 192.168.7.2
#    netmask 255.255.255.252
#    network 192.168.7.0
#    gateway 192.168.7.1
```