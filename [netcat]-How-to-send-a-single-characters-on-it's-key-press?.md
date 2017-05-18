https://lists.debian.org/debian-user/2009/01/msg01070.html
https://superuser.com/questions/429128/how-can-i-force-netcat-to-send-my-input-immediately-not-just-on-newlines

```
$ stty -icanon min 1 time 0
$ nc 10.0.10.0 4001
```