### UDP Server @ 192.168.56.1
#### Console #1
```
$ socat -,icanon=0,echo=0 UDP-LISTEN:1025,fork,reuseaddr,range=192.168.56.101/32
```
#### Console #2
```
$ socat -,icanon=0,echo=0 UDP-LISTEN:1025,fork,reuseaddr,range=192.168.56.102/32
```

### UDP Client #1 @ 192.168.56.101
```
$ socat -,icanon=0,echo=0 UDP:192.168.56.1:1025
```
### UDP Client #2 @ 192.168.56.102
```
$ socat -,icanon=0,echo=0 UDP:192.168.56.1:1025
```