ref.: http://dev.iachieved.it/iachievedit/exploring-img-files-on-linux/

```
~ $ wget https://debian.beagleboard.org/images/bone-debian-9.1-iot-armhf-2017-09-21-4gb.img.xz
--2017-10-11 16:22:08--  https://debian.beagleboard.org/images/bone-debian-9.1-iot-armhf-2017-09-21-4gb.img.xz
Resolving debian.beagleboard.org (debian.beagleboard.org)... 52.26.75.20
Connecting to debian.beagleboard.org (debian.beagleboard.org)|52.26.75.20|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 456288400 (435M) [application/octet-stream]
Saving to: `bone-debian-9.1-iot-armhf-2017-09-21-4gb.img.xz'

100%[======================================>] 456,288,400 6.23M/s   in 82s     

2017-10-11 16:23:31 (5.28 MB/s) - `bone-debian-9.1-iot-armhf-2017-09-21-4gb.img.xz' saved [456288400/456288400]

~ $ xz --decompress bone-debian-9.1-iot-armhf-2017-09-21-4gb.img.xz
~ $ sudo losetup -f bone-debian-9.1-iot-armhf-2017-09-21-4gb.img
~ $ sudo losetup -a
/dev/loop0: [0801]:6562910 (/home/leesy/bone-debian-9.1-iot-armhf-2017-09-21-4gb.img)
~ $ sudo fdisk -l /dev/loop0

Disk /dev/loop0: 3565 MB, 3565158400 bytes
112 heads, 62 sectors/track, 1002 cylinders, total 6963200 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk identifier: 0xc10078a0

      Device Boot      Start         End      Blocks   Id  System
/dev/loop0p1   *        8192     6963199     3477504   83  Linux
~ $ sudo kpartx -l /dev/loop0
loop0p1 : 0 6955008 /dev/loop0 8192
~ $ sudo kpartx -a /dev/loop0
~ $ sudo file -sL /dev/mapper/loop0p1 
/dev/mapper/loop0p1: Linux rev 1.0 ext4 filesystem data, UUID=e4c7f8ab-0a5d-41ed-96d9-9b7bb4a74655, volume name "rootfs" (extents) (large files) (huge files)
~ $ mkdir bbb_rootfs # We will mount the partition(ext4) here
~ $ sudo mount /dev/mapper/loop0p1 bbb_rootfs
~ $ ls -al bbb_rootfs/
total 108
drwxr-xr-x 21 root  root   4096 Sep 22 06:03 .
drwxr-xr-x 58 leesy leesy  4096 Oct 11 16:31 ..
-rw-r--r--  1 root  root   1359 Sep 22 10:43 bbb-uEnv.txt
drwxr-xr-x  2 root  root   4096 Sep 22 05:56 bin
drwxr-xr-x  4 root  root   4096 Sep 22 10:43 boot
drwxr-xr-x  4 root  root   4096 Sep 22 05:40 dev
drwxr-xr-x 81 root  root   4096 Sep 22 06:03 etc
drwxr-xr-x  3 root  root   4096 Sep 22 06:01 home
-rw-r--r--  1 root  root     40 Sep 22 10:43 ID.txt
drwxr-xr-x 13 root  root   4096 Sep 22 05:58 lib
drwx------  2 root  root  16384 Sep 22 10:43 lost+found
drwxr-xr-x  2 root  root   4096 Sep 22 05:40 media
drwxr-xr-x  2 root  root   4096 Sep 22 05:40 mnt
-rw-r--r--  1 root  root   1008 Sep 22 10:43 nfs-uEnv.txt
drwxr-xr-x  6 root  root   4096 Sep 22 10:43 opt
drwxr-xr-x  2 root  root   4096 Jul 13 22:04 proc
drwx------  5 root  root   4096 Sep 22 05:59 root
drwxr-xr-x  2 root  root   4096 Jul 13 22:04 run
drwxr-xr-x  2 root  root   4096 Sep 22 05:55 sbin
drwxr-xr-x  2 root  root   4096 Sep 22 05:40 srv
drwxr-xr-x  2 root  root   4096 Jul 13 22:04 sys
drwxrwxrwt  2 root  root   4096 Sep 22 06:03 tmp
drwxr-xr-x 11 root  root   4096 Sep 22 05:58 usr
drwxr-xr-x 12 root  root   4096 Sep 22 05:47 var
```

Reverse the process
```
~ $ sudo umount bbb_rootfs
~ $ sudo kpartx -d /dev/loop0
~ $ sudo losetup -d /dev/loop0
```