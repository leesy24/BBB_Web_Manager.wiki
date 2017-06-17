### UDP Server @ 192.168.56.1
#### Console #1
```
$ socat -,icanon=0,echo=0 UDP-LISTEN:1025,fork,reuseaddr,range=192.168.56.101/32
```
#### Console #2
```
$ socat -,icanon=0,echo=0 UDP-LISTEN:1025,fork,reuseaddr,range=192.168.56.102/32
```

### UDP Unicast Client #1 @ 192.168.56.101
```
$ socat -,icanon=0,echo=0 UDP:192.168.56.1:1025
```
### UDP Unicast Client #2 @ 192.168.56.102
```
$ socat -,icanon=0,echo=0 UDP:192.168.56.1:1025
```
### UDP Broadcast Client #1 @ 192.168.56.101
```
$ socat -,icanon=0,echo=0 UDP4-DATAGRAM:192.168.56.255:1025,broadcast,range=192.168.56.0/24
```
### UDP Broadcast Client #2 @ 192.168.56.102
```
$ socat -,icanon=0,echo=0 UDP4-DATAGRAM:192.168.56.255:1025,broadcast,range=192.168.56.0/24
```