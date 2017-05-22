### Relay Serial to TCP Server with Single-Connection

```
$ cat ser2net_ttyO1_tcp_single.conf
ipv4,tcp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=1
```

### Relay Serial to TCP Server with Multi-Connection

```
$ cat ser2net_ttyO1_tcp_multi.conf
ipv4,tcp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10
```

### Relay Serial to UDP Server with Single-Connection

```
$ cat ser2net_ttyO1_udp_single.conf
ipv4,udp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=1
```

### Relay Serial to UDP Server with Multi-Connection

```
$ cat ser2net_ttyO1_udp_multi.conf
ipv4,udp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10
```