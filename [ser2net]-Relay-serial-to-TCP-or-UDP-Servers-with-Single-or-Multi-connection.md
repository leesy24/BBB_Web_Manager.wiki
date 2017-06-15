### Relay Serial to TCP Server with Single-Connection

```
$ cat ser2net_ttyO1_tcp_single.conf
ipv4,tcp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=1
$ ser2net -n -c ser2net_ttyO1_tcp_single.conf
```

### Relay Serial to TCP Server with Multi-Connection

```
$ cat ser2net_ttyO1_tcp_multi.conf
ipv4,tcp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10
$ ser2net -n -c ser2net_ttyO1_tcp_multi.conf
```

### Relay Serial to UDP Server with Single-Connection

```
$ cat ser2net_ttyO1_udp_single.conf
ipv4,udp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=1
$ ser2net -n -c ser2net_ttyO1_udp_single.conf
```

### Relay Serial to UDP Server with Multi-Connection

```
$ cat ser2net_ttyO1_udp_multi.conf
ipv4,udp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10
$ ser2net -n -c ser2net_ttyO1_udp_multi.conf
```


### TCP Client example
```
$ socat -,icanon=0,echo=0 TCP:10.0.10.2:4001
```
or
```
$ socat -,icanon=0,echo=0 TCP:192.168.10.19:4001
```
or
```
$ socat -,icanon=0,echo=0 TCP:10.0.10.2:4002
```
or
```
$ socat -,icanon=0,echo=0 TCP:192.168.10.19:4002
```

### UDP Client example
```
$ socat -,icanon=0,echo=0 UDP:10.0.10.2:4001
```
or
```
$ socat -,icanon=0,echo=0 UDP:192.168.10.19:4001
```
or
```
$ socat -,icanon=0,echo=0 UDP:10.0.10.2:4002
```
or
```
$ socat -,icanon=0,echo=0 UDP:192.168.10.19:4002
```