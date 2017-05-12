```
$ lftp -u eddy,99999999 -e "cd /flash;get eddy_system.cfg eddy_dio.cfg eddy_gpio.cfg eddy_sio.cfg eddy_snmp.cfg eddy_wifi.cfg;exit" 192.168.0.223
$ chmod 666 *.cfg
$ scp *.cfg root@10.0.10.0:/etc/
$ scp *.cfg debian@10.0.10.0:~/
```

```
# vi /var/tmp/login.id
eddy
# vi /var/tmp/login.pw 
99999999
```

```
scp -r htdocs/* debian@10.0.10.0:/usr/local/www/
```
```
scp *.cgi debian@10.0.10.0:/usr/lib/cgi-bin/
```