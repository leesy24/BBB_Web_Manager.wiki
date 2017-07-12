https://github.com/nicupavel/emlog

### 1. Get source code

   ```bash
   ~$ git clone https://github.com/nicupavel/emlog.git
   ```

### 2. Ready Linux kernel header

   ```bash
   ~$ sudo apt-get install linux-headers-`uname -r`
   ...
   ```

### 3. Configure, compile, and install emlog

   If you want to compile emlog for use with the currently running kernel,
   simply run
   ```bash
   ~$ make
   ```

   Otherwise, you have to set either KVER (for linux kernel sources,
   located in `/lib/modules/<KVER>/build`) or KDIR (for any other path):
   ```bash
   ~$ make KDIR=/usr/src/linux
   ```

   Two files should be generated: the kernel module itself (`emlog.ko`),
   and the `nbcat` utility that will be described later.
   You can use them directly from the current directory or you can install them via
   ```bash
   ~$ make install
   ```

### 4. Load the emlog module into the kernel

   If you chose to use emlog directly from the current directly, insert
   the module into the kernel using the `insmod` command
   ```bash
   ~$ insmod emlog.ko
   ```

   Otherwise, `modprobe` should work after `depmod`:
   ```bash
   ~$ sudo depmod -a
   ~$ sudo modprobe emlog
   ```

   If successful, a message similar to
   ```
   emlog:emlog_init: version 0.60 running, major is 251, MINOR is 1.
   ```
   should show up in your kernel log (type `dmesg` to see it).
   You can also verify that the module has been inserted by
   typing `lsmod` or `cat /proc/modules`.

### 5. Create device files for emlog

   By default, a device file `/dev/emlog` is created (if you have devtmpfs
   mounted onto `/dev` and/or have udev running) with a minimal allocated buffer.
   It's ready to be written to/read from.

   If you need more devices/buffers, you should can use the `mkemlog` program
   to create device files that your processes can write to.

   Usage `mkemlog <logdevname> [size_in_kilobytes] [mode]`

#### 5.1 Examples usage mkemlog

   Create a log file with a 8k buffer with file permissions 0660

   ```bash
   ~$ mkemlog /tmp/testlog
   ```

   Create a log file with a 17k buffer with file permissions 0660

   ```bash
   ~$ mkemlog /tmp/testlog 17
   ```

   Create a log file with a 12k buffer with file permissions 0644
   ```bash
   ~$ mkemlog /tmp/testlog_12k 12 0644
   ```
   The mkemlog requires the `/dev/emlog` file to be created.

#### 5.2 Manually Creating emlogs

   If you do not have devtmpfs mounted onto `/dev` and/or have udev running,
   Then you can manually create emlogs using `mknod` to create device
   files that your processes can write to.
   You need to know two numbers: the major and the minor.
   You can find the major number by either of the following methods:
   ```bash
   ~$ ls -l /dev/emlog
   ~$ grep emlog /proc/devices
   (source /sys/class/emlog/emlog/uevent ; echo "$MAJOR")
   ~$ dmesg | grep emlog
   ```
   The minor number is used to indicate the *size* of the ring
   buffer for that device file, specified as the the number of
   kilobytes (e.g., 1024 bytes).  For example, to create an 8K buffer
   called 'testlog':
   ```bash
   ~$ mknod /tmp/testlog c 251 8
   ```

   You can create as many devices as you like.  Internally, emlog uses
   the file's inode and device numbers to identify the buffer to which
   the file refers. Note, that internal buffer size is currently limited to 128K.


### 6. Write to and read from your new device file

   Once the device file has been created, simply write to your device
   file as you would any normal named pipe, e.g.
   ```bash
   ~$ echo hello > /tmp/testlog
   ```

   Writes to the log will never block because the buffer never runs
   out of space; old data is simply overwritten by new data.

   You can read from the log in the normal way, e.g. using cat.  By
   default, reads block, just like `tail -f`, waiting for new log
   data.  For example:
   ```bash
   ~$ cat /tmp/testlog
   hello  [we immediately see the hello that we wrote in the previous step]
   _      [... and here's the cursor.  the 'cat' process is now
           blocked, waiting for new input.  New data will be displayed
           as it is written to the device by other processes.]
   ^C     [use control-c, for example, to stop reading.]
   ```

   As of version 0.40, emlog's buffers can be read and/or monitored
   by multiple concurrent readers correctly.  Data written to an
   emlog device will not disappear until it is overwritten by newer
   data, or the emlog module is removed.  (In versions 0.30 and
   earlier, data was removed from the buffer the first time it was
   read.)


### 7. Remove emlog when you're done

   Type `rmmod emlog` or `modprobe -r emlog` to remove the emlog kernel
   module and free all associated buffers.  This won't work until all emlog
   device files are closed.

### 8. How to install emlog kernel module loaded on boot?

   #### As sudo:

   #### 8.1 Edit the `/etc/modules` file and add the name of the module (without the .ko extension) on its own line. On boot he kernel will try to load all the modules named in this file.

   #### 8.2 Copy the module to a suitable folder in 

   '''bash
   /lib/modules/`uname -r`/kernel/drivers
   '''

   .

   In my case this was 

   '''bash
   /lib/modules/\`uname -r\`/kernel/drivers/pci
   '''

   .
   This will place the module in modprobe's database. I don't know if this can be a link.

   #### 8.3 Run `depmod`. This will find all the dependencies of your module.

   #### 8.4 At this point, I rebooted and then ran `lsmod | grep module-name` to confirm that the module was loaded at boot.
