### Relay Serial to TCP Server for Multi-Connection

```
$ cat ser2net_ttyO1_tcp_single.conf
ipv4,tcp,4001:raw:0:/dev/ttyO1:115200 NONE 1STOPBIT 8DATABITS max-connections=1
```
