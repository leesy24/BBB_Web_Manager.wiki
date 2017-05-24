https://askubuntu.com/questions/469143/how-to-enable-ssh-root-access-on-ubuntu-14-04

```
$ sudo vi /etc/ssh/sshd_config
```
PermitRootLogin without-password
===>
PermitRootLogin yes

```
$ sudo service ssh restart
```