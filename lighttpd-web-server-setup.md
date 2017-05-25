https://www.element14.com/community/community/designcenter/single-board-computers/next-gen_beaglebone/blog/2013/11/20/beaglebone-web-server--setup

https://wiki.archlinux.org/index.php/lighttpd

https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=345554

```
$ sudo apt-get update
...
$ sudo apt-get install lighttpd
...
$ sudo lighty-enable-mod cgi
...
```
```
$ sudo systemctl restart lighttpd.service
...
```
or
```
$ sudo service lighttpd restart
```

```
debian@beaglebone:/usr/local/www/images$ cat /etc/lighttpd/conf-enabled/10-cgi.conf 
...
alias.url += ( "/cgi-bin/" => "/usr/lib/cgi-bin/" )
...
```

```
debian@beaglebone:/usr/local/www/images$ vi /etc/lighttpd/lighttpd.conf 
...
#server.document-root        = "/var/www/html"
server.document-root        = "/usr/local/www"
...
```