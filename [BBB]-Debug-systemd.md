ref. https://wiki.debian.org/systemd

> Debugging
>
> Sometimes it is necessary to investigate why systemd hangs on startup or on reboot/shutdown.
>
> Solution #0: Remove "quiet" from Kernel command line (so called "cmdline" or "grub line")
>
> ...

In BBB, you can see "quiet" option on /boot/uEnv.txt as below.

```
...
cmdline=coherent_pool=1M net.ifnames=0 quiet cape_universal=enable
...
```
