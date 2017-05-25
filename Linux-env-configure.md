CGI를 통해 reboot 명령을 동작하도록 하기 위해서는 sudo reboot을 이용하여야 하는데... web server가 sudo를 암호입력 없이 동작하게 하려면 아래와 같이 변경하여야 한다.

```
$ sudo vi /etc/sudoers
...
#includedir /etc/sudoers.d
www-data ALL=NOPASSWD:/sbin/reboot
```
```
:w!
:q
```
```
$ sudo service sudo restart
```
