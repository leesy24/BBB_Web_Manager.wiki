### Run ser2net with option "-p localhost,64001".
 this run ser2net with control port accept ip is localhost(ex. 127.0.0.1) and port is 64001.
```
$ ser2net -p localhost,64001
```

if you want connect from other than localhost, run ser2net with option "-p 64001".
```
$ ser2net -p 64001
```

Done the control port config of ser2net.

### Run telnet with target ip and port.
#### Configured to TCP Server by ser2net.conf
```
$ telnet localhost 64001
Trying ::1...
Connected to localhost.
Escape character is '^]'.
-> help
exit - leave the program.
help - display this help.
version - display the version of this program.
monitor <type> <tcp port> - display all the input for a given port on
       the calling control port.  Only one direction may be monitored
       at a time.  The type field may be 'tcp' or 'term' and specifies
       whether to monitor data from the TCP port or from the serial port
       Note that data monitoring is best effort, if the controller port
       cannot keep up the data will be silently dropped.  A controller
       may only monitor one thing and a port may only be monitored by
       one controller.
monitor stop - stop the current monitor.
disconnect <tcp port> - disconnect the tcp connection on the port.
showport [<tcp port>] - Show information about a port. If no port is
       given, all ports are displayed.
showshortport [<tcp port>] - Show information about a port in a one-line
       format. If no port is given, all ports are displayed.
setporttimeout <tcp port> <timeout> - Set the amount of time in seconds
       before the port connection will be shut down if no activity
       has been seen on the port.
setportconfig <tcp port> <config> - Set the port configuration as in
       the device configuration in the ser2net.conf file.  Valid options
       are: 300, 1200, 2400, 4800, 9600, 19200, 38400, 57600, 115200, 
       EVEN, ODD, NONE, 1STOPBIT, 2STOPBITS, 7DATABITS, 8DATABITS, 
       LOCAL (ignore modem control), [-]RTSCTS, [-]XONXOFF.
       Note that these will not change until the port is disconnected
       and connected again.
setportcontrol <tcp port> <controls>
       Dynamically modify the characteristics of the port.  These are
       immedaite and won't live between connections.  Valid controls are
       DTRHI, DTRLO, RTSHI, and RTSLO.
setportenable <tcp port> <enable state> - Sets the port operation state.
       Valid states are:
         off - The port is shut down
         raw - The port is up and all I/O is transferred
         rawlp - The port is up and the input is transferred to dev
         telnet - The port is up and the telnet negotiation protocol
                  runs on the port.
-> showshortport
Port name              Type   Timeout Remote address         Device                 TCP to device  Device to TCP     TCP in   TCP out    Dev in   Dev out State
ipv4,tcp,4001          raw          0 10.0.10.2,32839        /dev/ttyO1             waiting input  waiting input          6        12        12        12 115200 1STOPBIT 8DATABITS NONE RTSHI DTRHI 
-> 
```
#### or Configured to UDP Server by ser2net.conf
```
debian@beaglebone:~$ telnet localhost 64001
Trying ::1...
Connected to localhost.
Escape character is '^]'.
-> showshortport
Port name              Type   Timeout Remote address         Device                 TCP to device  Device to TCP     TCP in   TCP out    Dev in   Dev out State
ipv4,udp,4001          raw          0 10.0.10.0,34202        /dev/ttyO1             waiting input  waiting input          6         6         6        12 115200 1STOPBIT 8DATABITS NONE RTSHI DTRHI 
-> 
```
Will not work by nc(netcat). I don't know why?

### Monitor all the input from serial port.
#### Configured to TCP Server by ser2net.conf
```
$ telnet localhost 64001
Trying ::1...
Connected to localhost.
Escape character is '^]'.
-> monitor term ipv4,tcp,4001
```
#### or Configured to UDP Server by ser2net.conf
```
-> monitor term ipv4,udp,4001
```

### Monitor all the input from network.
#### Configured to TCP Server by ser2net.conf
```
$ telnet localhost 64001
Trying ::1...
Connected to localhost.
Escape character is '^]'.
-> monitor tcp ipv4,tcp,4001
```
#### or Configured to UDP Server by ser2net.conf
```
-> monitor tcp ipv4,udp,4001
```
