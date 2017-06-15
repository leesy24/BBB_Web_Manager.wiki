## Relay Serial to TCP Server @ Target(10.0.10.0)

### Relay Serial to TCP Server with Single-Connection

```
$ cat ser2net_ttyO1_tcp_single.conf
ipv4,tcp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=1
$ ser2net -p localhost,64001 -n -c ser2net_ttyO1_tcp_single.conf
```

### Relay Serial to TCP Server with Multi-Connection

```
$ cat ser2net_ttyO1_tcp_multi.conf
ipv4,tcp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10
$ ser2net -p localhost,64001 -n -c ser2net_ttyO1_tcp_multi.conf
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
$ cat ser2net_ttyO1_udp_single.conf
ipv4,udp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=1
$ ser2net -p localhost,64001 -n -c ser2net_ttyO1_udp_single.conf
```

### Relay Serial to UDP Server with Multi-Connection

```
$ cat ser2net_ttyO1_udp_multi.conf
ipv4,udp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10
$ ser2net -p localhost,64001 -n -c ser2net_ttyO1_udp_multi.conf
```

### UDP Client example @ Host
```
$ socat -,icanon=0,echo=0 UDP:10.0.10.0:4001
```
or
```
$ socat -,icanon=0,echo=0 UDP:10.0.10.0:4002
```
