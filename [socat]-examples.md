```
1) ser2net에서 
   : TCP MC 동작 중 UDP connection 동작 확인 결과 하나의 serial port에 대하여 여러개의 ser2net.conf에 의한 접속이 불가함
   : 따라서, socat의 TCP to UDP client 기능 이용하여 UDP MC 동작 확인 완료
      * BBB_192.168.10.21 ~ $ socat UDP4-LISTEN:3021,fork TCP4:localhost:3020
      * Linux_192.168.10.22 ~ $ nc -u 192.168.10.21 3021
      * Linux_192.168.10.23 ~ $ nc -u 192.168.10.21 3021
   : socat의 TCP to UDP server 기능 이용하여 UDP MC 동작 확인 완료
      * Linux_192.168.10.22 ~ $ socat - UDP4-LISTEN:3021
      * Linux_192.168.10.23 ~ $ socat - UDP4-LISTEN:3021
      * BBB_192.168.10.21 ~ $ socat TCP4:localhost:3020 UDP4:192.168.10.22:3021 & socat TCP4:localhost:3020 UDP4:192.168.10.23:3021 &
```

https://www.acmesystems.it/socat
```
socat /dev/ttyS2,b115200,raw,echo=0 TCP:terzo.acmesystems.it:2002
socat /dev/ttyS4,b115200,raw,echo=0 TCP:terzo.acmesystems.it:2004
```