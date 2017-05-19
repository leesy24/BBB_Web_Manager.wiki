https://www.cyberciti.biz/faq/linux-unix-running-sudo-command-without-a-password/

```
$ sudo visudo
...
#includedir /etc/sudoers.d
debian  ALL=(ALL) NOPASSWD:ALL

$ sudo service sudo restart
```
