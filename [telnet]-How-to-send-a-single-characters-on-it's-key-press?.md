https://ubuntuforums.org/showthread.php?t=2054502

telnet을 mode character로 설정되도록 하려면 아래와 같이 ~/.telnetrc 파일을 생성하고(or 열어) 작성한다.
```
$ vi ~/.telnetrc
DEFAULT
   mode character
$ telnet 10.0.10.0 4001
```

특정 telnet 서버에 접속시 mode character를 설정하고 싶으면 아래와 같이 작성한다.
```
$ vi ~/.telnetrc
10.0.10.0
   mode character
$ telnet 10.0.10.0 4001
```

telnet 접속된 상태에서 mode character로 설정하려면 아래와 같이 입력한다.
```
^]mode character
```


cygwin telnet의 경우 .telnetrc가 바로 반영되지 않고 ^]후 "Enter"를 하여야 반영되어 character mode로 동작한다. :(