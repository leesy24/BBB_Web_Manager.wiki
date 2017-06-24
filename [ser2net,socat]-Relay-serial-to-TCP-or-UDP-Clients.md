## Relay Serial to TCP Client @ Target

### First, Relay Serial to UDP Server for localhost only by ser2net

```
$ cat ttyO1.conf
ipv4,udp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10 remaddr=ipv4,udp,localhost,0
$ ser2net -p localhost,64001 -n -c ttyO1.conf
```

### Second, Relay UDP Client(for localhost) to TCP Client for remote host by socat

```
$ while :; do socat UDP:localhost:4001 TCP:10.0.10.2:4001,forever; sleep 0; done
```

### Config systemd service for Relay Serial to UDP Server for localhost only

```
$ cd /etc
$ sudo vi ttyO1.conf
ipv4,udp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10 remaddr=ipv4,udp,localhost,0

$ cd /lib/systemd/system
$ sudo vi ttyO1.service
[Unit]
Description=Relay Serial /dev/ttyO1 to UDP Server for localhost
After=syslog.target

[Service]
ExecStart=/usr/local/sbin/ser2net -p localhost,64001 -n -c /etc/ttyO1.conf

[Install]
WantedBy=multi-user.target
Alias=ttyO1.service

$ sudo systemctl enable ttyO1.service
$ sudo systemctl start ttyO1.service
```

### Config systemd service for Relay UDP Client(for localhost) to TCP Client for remote host
```
$ cd /lib/systemd/system
$ sudo vi ttyO1_sub.service
[Unit]
Description=Sub service for /dev/ttyO1, Relay UDP Client(for localhost) to TCP Client
#After=network.target
After=syslog.target
StartLimitIntervalSec=0

[Service]
ExecStart=/usr/bin/socat UDP:localhost:4001 TCP:10.0.10.2:4001,forever
KillMode=mixed
RestartSec=1
Restart=always

[Install]
WantedBy=multi-user.target
Alias=ttyO1_sub.service

$ sudo systemctl enable ttyO1_sub.service
$ sudo systemctl start ttyO1_sub.service
```
or
```
$ cd /etc
$ sudo vi ttyO1_sub.sh
#! /bin/sh
/usr/bin/socat UDP:localhost:4001 TCP:10.0.10.2:4001,forever
exit $?

$ cd /lib/systemd/system
$ sudo vi ttyO1_sub.service
[Unit]
Description=Sub service for /dev/ttyO1, Relay UDP Client(for localhost) to TCP Client
#After=network.target
After=syslog.target
StartLimitIntervalSec=0

[Service]
ExecStart=/etc/ttyO1_sub.sh
KillMode=mixed
RestartSec=1
Restart=always

[Install]
WantedBy=multi-user.target
Alias=ttyO1_sub.service

$ sudo systemctl enable ttyO1.service
$ sudo systemctl start ttyO1.service
```

### TCP Server example @ Host(10.0.10.2)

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

## Relay Serial to UDP Client @ Target

### First, Relay Serial to TCP Server for localhost only by ser2net

```
$ cat ttyO1.conf
ipv4,tcp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10 remaddr=ipv4,tcp,localhost,0
$ ser2net -p localhost,64001 -n -c ttyO1.conf
```

### Second, Relay TCP Client(for localhost) to UDP Client for remote host by socat

```
$ while :; do socat TCP:localhost:4001 UDP:10.0.10.2:4001; sleep 0; done
```

### Config systemd service for Relay Serial to TCP Server for localhost only

```
$ cd /etc
$ sudo vi ttyO1.conf
ipv4,tcp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10 remaddr=ipv4,tcp,localhost,0

$ cd /lib/systemd/system
$ sudo vi ttyO1.service
[Unit]
Description=Relay Serial /dev/ttyO1 to TCP Server for localhost
After=syslog.target

[Service]
ExecStart=/usr/local/sbin/ser2net -p localhost,64001 -n -c /etc/ttyO1.conf

[Install]
WantedBy=multi-user.target
Alias=ttyO1.service

$ sudo systemctl enable ttyO1.service
$ sudo systemctl start ttyO1.service
```

### Config systemd service for Relay TCP Client(for localhost) to UDP Client for remote host
```
$ cd /lib/systemd/system
$ sudo vi ttyO1_sub.service
[Unit]
Description=Sub service for /dev/ttyO1, Relay TCP Client(for localhost) to UDP Client
#After=network.target
After=syslog.target
StartLimitIntervalSec=0

[Service]
ExecStart=/usr/bin/socat TCP:localhost:4001 UDP:10.0.10.2:4001
KillMode=mixed
RestartSec=1
Restart=always

[Install]
WantedBy=multi-user.target
Alias=ttyO1_sub.service

$ sudo systemctl enable TCPC_UDPC.service
$ sudo systemctl start TCPC_UDPC.service
```
or
```
$ cd /etc
$ sudo vi ttyO1_sub.sh
#! /bin/sh
/usr/bin/socat TCP:localhost:4001 UDP:10.0.10.2:4001
exit $?

$ cd /lib/systemd/system
$ sudo vi ttyO1_sub.service
[Unit]
Description=Sub service for /dev/ttyO1, Relay TCP Client(for localhost) to UDP Client
#After=network.target
After=syslog.target
StartLimitIntervalSec=0

[Service]
ExecStart=/etc/ttyO1_sub.sh
KillMode=mixed
RestartSec=1
Restart=always

[Install]
WantedBy=multi-user.target
Alias=ttyO1_sub.service

$ sudo systemctl enable ttyO1_sub.service
$ sudo systemctl start ttyO1_sub.service
```

### UDP Server example @ Host(10.0.10.2)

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
