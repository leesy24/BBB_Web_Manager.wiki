https://unix.stackexchange.com/questions/77874/transform-a-udp-unicast-packet-into-a-broadcast


```
socat -u -T1 UDP-LISTEN:1025,fork UDP-DATAGRAM:127.255.255.255:1025,broadcast
```
or
```
socat -u UDP-RECV:1025 UDP-DATAGRAM:255.255.255.255:1025,broadcast
```
