https://www.cyberciti.biz/faq/linux-unix-running-sudo-command-without-a-password/

```
$ sudo vi /etc/sudoers
```
```
...
#includedir /etc/sudoers.d
debian  ALL=(ALL) NOPASSWD:ALL
```
```
:w!
:q
```
```
$ sudo service sudo restart
```
