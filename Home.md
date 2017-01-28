Welcome to the Kamikaze2 wiki!

This page is meant for developers trying to package a new Kamikaze image.
If you're a user and want to look for information on how to **use and configure** Kamikaze images, head on over to the [Thing-Printer wiki instead!](http://wiki.thing-printer.com/index.php?title=Kamikaze_2_1)

How to build Kamikaze 2.1:

* flash Ubuntu https://rcn-ee.com/rootfs/2017-01-13/microsd/bone-ubuntu-16.04.1-console-armhf-2017-01-13-2gb.img.xz to an SD card
* boot from SD with ethernet plugged in (requirement from Ubuntu, sorry!) - the distro will run from the SD card
* login with ubuntu:temppwd credentials and execute:

>     sudo su
>     passwd # set the root password to kamikaze
>     cd /usr/src && git clone --depth 1 https://github.com/goeland86/Kamikaze2.git
>     cd Kamikaze2
>     script /root/prep_ubuntu.log
>     sh prep_ubuntu.sh
>     reboot

* wait for BBB to reboot, then login via SSH as root:kamikaze now

>     script /root/make-kamikaze.log
>     cd /usr/src/Kamikaze2/ && sh make-kamikaze-2.1.sh
>     shutdown -h now

* remove SD from BBB. On a linux/MacOS machine, mount the SD card.
* open /boot/uEnv.txt from SD card, uncomment the last line (eMMC flasher command)
* execute SD extraction script below

The extraction script that I use is very simple, extractSD.sh contains this:

>     #!/bin/bash
>     DISK=/dev/mmcblk0
>     PART="$DISK""p1"
>     umount $PART
>     DISKSIZE=`blockdev --getsize64 $PART`
>     DISKSIZE=`echo "$DISKSIZE / 1024" | bc`
>     echo "Disk size is $DISKSIZE kilobytes."
>     COUNT=`echo $DISKSIZE + 1024 | bc`
>     IMG=$1
>     dd if=$DISK bs=1kB count=$COUNT | pv | xz -c | dd of=$IMG

Then I execute:

>     sh extractSD.sh kamikaze2.1.img.xz