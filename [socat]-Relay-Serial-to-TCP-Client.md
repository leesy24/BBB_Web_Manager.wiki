## Relay Serial to TCP Client

https://www.acmesystems.it/socat

for ttyO1...
```
$ while :; do socat /dev/ttyO1,b115200,cs7,parenb=0,cstopb=0,raw,echo=0,icanon=0 TCP:10.0.10.2:4001,forever; sleep 0; done
```
or for ttyO2...
```
$ while :; do socat /dev/ttyO2,b115200,cs7,parenb=0,cstopb=0,raw,echo=0,icanon=0 TCP:10.0.10.2:4001,forever; sleep 0; done
```

## systemd service for Relay Serial to TCP Client

```
$ cd /lib/systemd/system
$ sudo vi ttyO1.service
[Unit]
Description=Relay Serial /dev/ttyO1 to TCP Client
#After=network.target
After=syslog.target
StartLimitIntervalSec=0

[Service]
ExecStart=/usr/bin/socat /dev/ttyO1,b115200,cs7,parenb=0,cstopb=0,raw,echo=0,icanon=0 TCP:10.0.10.2:4001,forever
KillMode=mixed
RestartSec=1
Restart=always

[Install]
WantedBy=multi-user.target
Alias=ttyO1.service

$ sudo systemctl enable ttyO1.service
$ sudo systemctl start ttyO1.service
```
or
```
$ cd /etc
$ sudo vi ttyO1.sh
#! /bin/sh
/usr/bin/socat /dev/ttyO1,b115200,cs7,parenb=0,cstopb=0,raw,echo=0,icanon=0 TCP:10.0.10.2:4001,forever
exit $?

$ cd /lib/systemd/system
$ sudo vi ttyO1.service
[Unit]
Description=Relay Serial /dev/ttyO1 to TCP Client
#After=network.target
After=syslog.target
StartLimitIntervalSec=0

[Service]
ExecStart=/etc/ttyO1.sh
KillMode=mixed
RestartSec=1
Restart=always

[Install]
WantedBy=multi-user.target
Alias=ttyO1.service

$ sudo systemctl enable ttyO1.service
$ sudo systemctl start ttyO1.service
```

## TCP Server example @ Host(10.0.10.2)

```
$ socat -,icanon=0,echo=0 TCP-LISTEN:4001,fork
```
or
```
$ socat -,icanon=0,echo=0 TCP-LISTEN:4001,fork,reuseaddr
```
or
```
$ stty -echo -icanon min 1 time 0
$ while :; do nc -l 4001; echo exited.; sleep 1; done
$ stty echo icanon
```
