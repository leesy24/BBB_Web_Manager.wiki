```
1) ser2net에서 
   : TCP Server MC 동작 중 UDP Server 동작 확인 결과 하나의 serial port에 대하여 여러개의 ser2net.conf에 의한 동작 설정이 불가함
   : 따라서, socat의 TCP Client to UDP Server 기능 이용하여 UDP Server MC 동작 확인 완료
      * BBB_192.168.10.21 ~ $ socat UDP4-LISTEN:3021,fork TCP4:localhost:3020
      * Linux_192.168.10.22 ~ $ nc -u 192.168.10.21 3021
      * Linux_192.168.10.23 ~ $ nc -u 192.168.10.21 3021
   : socat의 TCP Client to UDP Client 기능 이용하여 UDP Client MC 동작 확인 완료
      * Linux_192.168.10.22 ~ $ socat - UDP4-LISTEN:3021
      * Linux_192.168.10.23 ~ $ socat - UDP4-LISTEN:3021
      * BBB_192.168.10.21 ~ $ socat TCP4:localhost:3020 UDP4:192.168.10.22:3021 & socat TCP4:localhost:3020 UDP4:192.168.10.23:3021 &
```