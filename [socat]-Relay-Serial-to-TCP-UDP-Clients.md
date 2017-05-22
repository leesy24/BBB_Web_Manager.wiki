```
1) ser2net에서 
   : TCP MC 동작 중 UDP connection 동작 확인 결과 하나의 serial port에 대하여 여러개의 ser2net.conf에 의한 접속이 불가함
   : 따라서, socat의 TCP to UDP client 기능 이용하여 UDP MC 동작 확인 완료
      * BBB_192.168.10.21 ~ $ socat UDP4-LISTEN:3021,fork TCP4:localhost:3020
      * Linux_192.168.10.22 ~ $ nc -u 192.168.10.21 3021
      * Linux_192.168.10.23 ~ $ nc -u 192.168.10.21 3021
   : socat의 TCP to UDP server 기능 이용하여 UDP MC 동작 확인 완료
      * Linux_192.168.10.22 ~ $ socat - UDP4-LISTEN:3021
      * Linux_192.168.10.23 ~ $ socat - UDP4-LISTEN:3021
      * BBB_192.168.10.21 ~ $ socat TCP4:localhost:3020 UDP4:192.168.10.22:3021 & socat TCP4:localhost:3020 UDP4:192.168.10.23:3021 &
```
$ cd /lib/systemd/system
$ sudo vi ttyO1_tcp-client.service
## Relay Serial to TCP Client

```
[Unit]
Description=Relay Serial /dev/ttyO1 to TCP Client
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
ExecStart=/usr/bin/socat /dev/ttyO1,b115200,raw,echo=0,icanon=0 TCP:10.0.10.2:4000,forever
KillMode=mixed
RestartSec=1
Restart=always


[Install]
WantedBy=multi-user.target
$ sudo systemctl enable ttyO1_tcp-client.service
$ sudo systemctl start ttyO1_tcp-client.service
```

https://www.acmesystems.it/socat

```
$ while :; do socat /dev/ttyO1,b115200,raw,echo=0,icanon=0 TCP:10.0.10.2:4000,forever; sleep 0; done
```
or
```
$ while :; do socat /dev/ttyO2,b115200,raw,echo=0,icanon=0 TCP:10.0.10.2:4000,forever; sleep 0; done
```

## systemd service for Relay Serial to TCP Client


## TCP Server example

```
$ while :; do nc -l 4000; sleep 0; done
```
