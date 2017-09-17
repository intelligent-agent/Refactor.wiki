Welcome to the Umikaze wiki!

This page is meant for developers trying to package a new Kamikaze image.
If you're a user and want to look for information on how to **use and configure** Kamikaze images, head on over to the [Thing-Printer wiki instead!](http://wiki.thing-printer.com/index.php?title=Kamikaze_2_1)

How to build Kamikaze 2.1:

* flash Ubuntu (from http://elinux.org/BeagleBoardUbuntu ), so far the images have been built based on https://rcn-ee.com/rootfs/2017-01-13/microsd/bone-ubuntu-16.04.1-console-armhf-2017-01-13-2gb.img.xz to an SD card
* boot from SD with ethernet (or USB) plugged in (requirement from Ubuntu, sorry!) - the distro will run from the SD card
* setup network forwarding through USB. For Ubuntu see https://elementztechblog.wordpress.com/2014/12/22/sharing-internet-using-network-over-usb-in-beaglebone-black/
* login with ubuntu:temppwd credentials and execute:

>     sudo su
>     passwd # set the root password to kamikaze
>     cd /usr/src && git clone --depth 1 https://github.com/intelligent-agent/Umikaze.git
>     cd Umikaze
>     script /root/prep_ubuntu.log
>     sh prep_ubuntu.sh
>     reboot

* wait for BBB to reboot, then login via SSH as root:kamikaze now

>     script /root/make-kamikaze.log
>     cd /usr/src/Umikaze/ && sh make-kamikaze-2.1.sh
>     shutdown -h now

* remove SD from BBB. On a linux/MacOS machine, mount the SD card.
* open /boot/uEnv.txt from SD card, uncomment the last line (eMMC flasher command)
* execute SD extraction script below

The extraction script that I use is very simple, now hosted here:
https://github.com/goeland86/extractSDImage

execute as so:

>     sh extractSD.sh Umikaze-<version>.img.xz