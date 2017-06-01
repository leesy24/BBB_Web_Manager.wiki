https://learn.adafruit.com/running-programs-automatically-on-your-tiny-computer/systemd-writing-and-enabling-a-service
https://github.com/eventhorizonpl/systemd-services/blob/master/ser2net.service
https://fedoraproject.org/wiki/User:Spot/Testing_systemd


```
~$ cd /lib/systemd/system/
```

```
~$ sudo vi ser2net_ttyO1.service
```

```
[Unit]
Description=ser2net for /dev/ttyO1
After=syslog.target

[Service]
ExecStart=/usr/local/sbin/ser2net -n -c /usr/local/sbin/ser2net_ttyO1.conf

[Install]
WantedBy=multi-user.target
Alias=ser2net_ttyO1.service
```

```
~$ sudo vi ser2net_ttyO2.service
```

```
[Unit]
Description=ser2net for /dev/ttyO2
After=syslog.target

[Service]
ExecStart=/usr/local/sbin/ser2net -n -c /usr/local/sbin/ser2net_ttyO2.conf

[Install]
WantedBy=multi-user.target
Alias=ser2net_ttyO2.service
```

```
~$ sudo systemctl enable ser2net_ttyO1.service
~$ sudo systemctl enable ser2net_ttyO2.service
```

```
~$ sudo systemctl start ser2net_ttyO1.service
~$ sudo systemctl start ser2net_ttyO2.service
```


Example of ser2net_ttyO1.conf and ser2net_ttyO2.conf
```
$ cat /usr/local/sbin/ser2net_ttyO1.conf
ipv4,tcp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10
$ cat /usr/local/sbin/ser2net_ttyO2.conf
ipv4,tcp,4002:raw:0:/dev/ttyO2:115200 NONE 1STOPBIT 8DATABITS max-connections=10
```