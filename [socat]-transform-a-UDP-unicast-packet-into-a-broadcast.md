https://unix.stackexchange.com/questions/77874/transform-a-udp-unicast-packet-into-a-broadcast


```
socat -u -T1 UDP-LISTEN:1234,fork UDP-DATAGRAM:255.255.255.255:5678,broadcast
```
or
```
socat -u UDP-RECV:1234 UDP-DATAGRAM:255.255.255.255:5678,broadcast
```
