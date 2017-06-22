
## Relay Serial to UDP Client

for ttyO1...
```
$ while :; do socat /dev/ttyO1,b115200,raw,echo=0,icanon=0 UDP:10.0.10.2:4001; sleep 0; done
```
or for ttyO2...
```
$ while :; do socat /dev/ttyO2,b115200,raw,echo=0,icanon=0 UDP:10.0.10.2:4001; sleep 0; done
```

## systemd service for Relay Serial to UDP Client

```
$ cd /lib/systemd/system
$ sudo vi ttyO1_udp-client.service
[Unit]
Description=Relay Serial /dev/ttyO1 to UDP Client
#After=network.target
After=syslog.target
StartLimitIntervalSec=0

[Service]
ExecStart=/usr/bin/socat /dev/ttyO1,b115200,raw,echo=0,icanon=0 UDP:10.0.10.2:4001
KillMode=mixed
RestartSec=1
Restart=always

[Install]
WantedBy=multi-user.target
Alias=ttyO01.service
$ sudo systemctl enable ttyO1_udp-client.service
$ sudo systemctl start ttyO1_udp-client.service
```

## UDP Server example @ Host(10.0.10.2)

```
$ socat -,icanon=0,echo=0 UDP-LISTEN:4001,fork
```
or
```
$ socat -,icanon=0,echo=0 UDP-LISTEN:4001,fork,reuseaddr
```
or
```
$ stty -echo -icanon min 1 time 0
$ while :; do nc -u -l 4001; echo exited.; sleep 1; done
$ stty echo icanon
```
