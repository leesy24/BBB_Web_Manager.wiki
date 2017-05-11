http://www.geekpage.jp/en/programming/linux-network/

SB_Network.o

SB_GetIp()
- http://www.geekpage.jp/en/programming/linux-network/get-ipaddr.php
```
Function	Eddy에할당된IP주소를읽어온다. 
Format	Unsigned int SB_GetIp (char *interface);
Parameter	Interface	네트워크인터페이스이름
WAN 포트는“eth0”, LAN 포트는“eth1”설정한다.
Returns	Unsigned int	IP 주소를Unsigned int 형으로반납한다.
Notice	Eddy 에설정된IP 주소를읽어오는것이아니라, 동작중인IP 주소
를.읽어온다. Eddy 가DHCP Client 로동작중인경우DHCP Server 
로부터할당받은네트워크IP 주소를읽어온다. 
IP 주소를스트링문자열로변환하려면아래를참조한다.
struct in_addr addr;
addr.s_addr = SB_GetIp ();
printf ("IP Address : %s  ", inet_ntoa(addr));
```

SB_GetMask()
- http://www.geekpage.jp/en/programming/linux-network/get-netmask.php
```
Function	Eddy에할당된Subnet Mask 주소를읽어온다.
Format	Unsigned int SB_GetMack (char *interface);
Parameter	Interface	읽어오고자하는인터페이스이름
WAN 포트는“eth0”, LAN 포트는“eth1”설정한다.
Returns	Unsigned int	Mask 주소를unsigned int 형으로반납한다.
Notice	SB_GetIp 와참조
```

SB_GetGateway()
- http://stackoverflow.com/questions/548105/default-gateway-in-c-on-linux
- http://www.binarytides.com/get-local-ip-c-linux/
- http://stackoverflow.com/questions/3288065/getting-gateway-to-use-for-a-given-ip-in-ansi-c
```
Function	Eddy에할당된Gateway 주소를읽어온다.
Format	Unsigned int SB_SetGeteway(void);
Parameter	None
Returns	Unsinged int	Geteway 주소를unsigned int 로반납한다.
Notice	SB_GetIp 와참조
```

SB_AliveTime()
- http://stackoverflow.com/questions/1540627/what-api-do-i-call-to-get-the-system-uptime
```
Function	Eddy 가기동한시간부터현재까지의동작시간을일,시간,분,초로계산하여반환한다.
Format	void SB_AliveTime (int *day, int *hour, int *min, int *sec);
Parameter	*day
*hour
*min
*sec 	동작한날짜(0 ~ )
시간(0 ~ 23)
분(0 ~ 59)
초(0 ~ 59)
Returns	None
Notice
```
