https://learn.adafruit.com/running-programs-automatically-on-your-tiny-computer/systemd-writing-and-enabling-a-service
https://github.com/eventhorizonpl/systemd-services/blob/master/ser2net.service
https://fedoraproject.org/wiki/User:Spot/Testing_systemd


```
~$ cd /lib/systemd/system/
```

```
~$ sudo vi ser2net.service
```

```
[Unit]
Description=ser2net
After=syslog.target

[Service]
Type=forking
ExecStart=/usr/local/sbin/ser2net

[Install]
WantedBy=multi-user.target
Alias=ser2net.service
```

```
~$ sudo systemctl enable ser2net.service
```

```
~$ sudo systemctl start ser2net.service
```
