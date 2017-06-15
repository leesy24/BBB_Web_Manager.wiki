## Relay Serial to TCP Client

### First, Relay Serial to UDP Server by ser2net

```
$ cat ser2net_ttyO1_udp_server_multi.conf
ipv4,udp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=10
$ ser2net -p 64001 -n -c ser2net_ttyO1_udp_server_multi.conf
```

### Second, Relay UDP Client to TCP Client by socat

```
$ while :; do socat UDP:localhost:4001 TCP:10.0.10.2:4001,forever; sleep 0; done
```


### TCP Client example
```
$ socat -,icanon=0,echo=0 TCP:10.0.10.2:4001
$ socat -,icanon=0,echo=0 TCP:192.168.10.19:4001
$ socat -,icanon=0,echo=0 TCP:10.0.10.2:4002
$ socat -,icanon=0,echo=0 TCP:192.168.10.19:4002
```

### UDP Client example
```
$ socat -,icanon=0,echo=0 UDP:10.0.10.2:4001
$ socat -,icanon=0,echo=0 UDP:192.168.10.19:4001
$ socat -,icanon=0,echo=0 UDP:10.0.10.2:4002
$ socat -,icanon=0,echo=0 UDP:192.168.10.19:4002
```