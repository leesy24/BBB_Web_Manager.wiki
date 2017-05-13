# 0. Pre-Requisite

   * MicroSD card capacity 8GB or larger.

   * PC or NoteBook that has SD(with MicroSD converter) or MicroSD card slot.

   * Windows OS installed PC or NoteBook.

   * Install Etcher that image writer. (https://www.etcher.io/)

   * Install BBB drivers. (Refer step2 of https://beagleboard.org/getting-started )

# 1. Download BBB latest image

   * Visit <http://beagleboard.org/latest-images>.

   * For example, Download "Debian 8.5 2016-05-13 4GB SD LXQT" images file name bone-debian-8.4-lxqt-4gb-armhf-2016-05-13-4gb.img.xz.

# 2. Write BBB latest image to MicroSD card

   * Insert MicroSD card to slot at PC or NoteBook.

   * Run Ether and write BBB latest image with followings.

![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_1.png)
![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_2.png)
![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_3.png)
![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_4.png)
![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_5.png)
![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_6.png)
![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_7.png)

   * It will take over 10 minutes.

![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_8.png)

   * It will take over 5 minutes.

![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_9.png)
![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_10.png)

# 3. Write BBB latest image to BBB from MicroSD card

   * Insert MicroSD card to MicroSD slot at BBB.

![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_11.png)

   * Power on by connecting USB cable with USB host port of PC or NoteBook and USB client port of BBB.

      -> After boot BBB, You can see COM port for BBB on PC or NoteBook as below "Gadget Serial(COM1)".

![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_12.png)

   * Open COMx port for BBB on Windows of PC or NoteBook.

![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_13.png)

   * Login with ID = debian and Password = temppwd.

![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_14.png)

   * Run "sudo vi /boot/uEnv.txt".

![](https://github.com/leesy24/BBB_images/blob/master/BBB_update_image_15.png)

   * Edit in /boot/uEnv.txt and Save&exit with ":wq".

```
##enable Generic eMMC Flasher:
##make sure, these tools are installed: dosfstools rsync
#cmdline=init=/opt/scripts/tools/eMMC/init-eMMC-flasher-v3.sh
```
-> Change to
```
##enable Generic eMMC Flasher:
##make sure, these tools are installed: dosfstools rsync
cmdline=init=/opt/scripts/tools/eMMC/init-eMMC-flasher-v3.sh
```

   * Power off and on of BBB.

   * Check User LEDs of BBB are sliding that mean is flashing eMMC.

      -> You must not power off and touch anythings.

   * It will take 10 minutes over.

   * Check User LEDs of BBB are all on and than all off that mean is finished flashing eMMC.

   * Power off BBB and than Extract MicroSD card from MicroSD slot at BBB

   * And than power on BBB.

   * After boot BBB, You can see latest SW image is running.

## End of document.
