http://alvinalexander.com/linux-unix/how-use-scp-without-password-backups-copy

먼저 local host에서 아래와 같이 진행한다.
```
user@local_host:~$ ssh-keygen.exe -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/home/user/.ssh/id_rsa):[ENTER]
Enter passphrase (empty for no passphrase):[ENTER]
Enter same passphrase again:[ENTER]
...
user@local_host:~$ scp .ssh/id_rsa.pub user@remote_host:~
...
user@remote_host's password:
id_rsa.pub                                    100%  395    48.8KB/s   00:00
```

이후, remote host에서 아래와 같이 진행한다.
```
user@remote_host:~$ mkdir .ssh
user@remote_host:~$ cp id_rsa.pub .ssh/authorized_keys
```

설정이 완료 되었고 이제 local host에서 아래와 같이 password 없이 동작하는지 확인한다.
```
user@local_host:~$ scp .ssh/id_rsa.pub user@remote_host:~
id_rsa.pub                                    100%  395    48.8KB/s   00:00
```
