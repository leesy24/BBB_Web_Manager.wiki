## Relay Serial to TCP Server @ Target(10.0.10.0)

### Relay Serial to TCP Server with Single-Connection

```
$ cat ser2net_ttyO1.conf
ipv4,tcp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=1
$ ser2net -p localhost,64001 -n -c ser2net_ttyO1.conf
```

### Relay Serial to TCP Server with Multi-Connection

```
$ cat ser2net_ttyO1.conf
ipv4,tcp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10
$ ser2net -p localhost,64001 -n -c ser2net_ttyO1.conf
```

### Config systemd service for Relay Serial to TCP Server

```
$ cd /etc
$ sudo vi ser2net_ttyO1.conf
ipv4,tcp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=1

$ cd /lib/systemd/system
$ sudo vi ttyO1.service
[Unit]
Description=Relay Serial /dev/ttyO1 to TCP Server
After=syslog.target

[Service]
ExecStart=/usr/local/sbin/ser2net -p localhost,64001 -n -c /etc/ser2net_ttyO1.conf

[Install]
WantedBy=multi-user.target
Alias=ttyO1.service

$ sudo systemctl enable ttyO1.service
$ sudo systemctl start ttyO1.service
```

### TCP Client example @ Host
```
$ socat -,icanon=0,echo=0 TCP:10.0.10.0:4001
```
or
```
$ socat -,icanon=0,echo=0 TCP:10.0.10.0:4002
```

## Relay Serial to UDP Server @ Target(10.0.10.0)

### Relay Serial to UDP Server with Single-Connection

```
$ cat ser2net_ttyO1.conf
ipv4,udp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=1
$ ser2net -p localhost,64001 -n -c ser2net_ttyO1.conf
```

### Relay Serial to UDP Server with Multi-Connection

```
$ cat ser2net_ttyO1.conf
ipv4,udp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10
$ ser2net -p localhost,64001 -n -c ser2net_ttyO1.conf
```

### Config systemd service for Relay Serial to UDP Server

```
$ cd /etc
$ sudo vi ser2net_ttyO1.conf
ipv4,udp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10

$ cd /lib/systemd/system
$ sudo vi ttyO1.service
[Unit]
Description=Relay Serial /dev/ttyO1 to UDP Server
After=syslog.target

[Service]
ExecStart=/usr/local/sbin/ser2net -p localhost,64001 -n -c /etc/ser2net_ttyO1.conf

[Install]
WantedBy=multi-user.target
Alias=ttyO1.service

$ sudo systemctl enable ttyO1.service
$ sudo systemctl start ttyO1.service
```

### UDP Client example @ Host
```
$ socat -,icanon=0,echo=0 UDP:10.0.10.0:4001
```
or
```
$ socat -,icanon=0,echo=0 UDP:10.0.10.0:4002
```
