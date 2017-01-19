# Image Creation Logic
This wiki page is intended to explain the overall logic and any gotchas related to Kamikaze image creation.


## Initial BeagleBoard Setup
This section covers the very initial steps of writing out a base clean image to the BeagleBone.

1. Download base image from [HERE](https://rcn-ee.com/rootfs/2017-01-13/microsd/bone-ubuntu-16.04.1-console-armhf-2017-01-13-2gb.img.xz)

2. Download [ETCHER](https://etcher.io/) and install.

3. Use etcher to write downloaded base image to SD card(minimum size 4gb SD).

4. Insert SD card into BeagleBone

5. Press and hold down S2 button(on top of board near SD card socket)

6. While holding S2, press POWER button or insert power cable/usb

7. Continue to hold S2 button until after 4 leds have lit up in sequence and gone out


## Connect to board and internet
Now that the base image has been written and booted off of we can continue to prepare the base OS for Kamikaze.

SSH into BeagleBone via USB, password is 'temppwd':

    ssh ubuntu@192.168.7.2

Sudo up to root, password is 'temppwd':

    sudo -i

###Connect to internet
If using standard BeagleBone with ethernet, plug in network cable and wait for link lights.

If using wireless BeagleBone you will need to connect to the wireless access point:

Turn on wireless adapter:

    ifconfig wlan0 up

Scan wireless for available access points(essid) and access type(ie: ieee)

    iwlist wlan0 scanning | grep 'ESSID:\|IE: IEEE'

Connect to wireless, replace sections within <..> with actual values. Follow the starred section per your internet connection type:

####No wireless security

    iwconfig wlan0 essid <wireless-ssid>

####WPA wireless

This command will return to the next line and wpa_passphrase will wait for you to type in the wifi passphrase followed by enter:

    $ wpa_passphrase <wireless-ssid> > wpa.conf
    <wireless-password>

This will establish the actual connection:

    wpa_supplicant -B -Dwext -iwlan0 -cwpa.conf

###Request an DHCP lease:

    dhclient wlan0

## Prepare Base Image
Clone the Kamikaze2 git repo:

    cd /usr/src && git clone --depth 1 http://github.com/goeland86/Kamikaze2.git

or if you want the dev branch:

    cd /usr/src && git clone --branch dev --depth 1 http://github.com/goeland86/Kamikaze2.git

Execute the prep_ubuntu.sh script to prepare the base system:

    cd /usr/src/Kamikaze2 && /usr/src/Kamikaze2/prep_ubuntu.sh

Reboot after end of script while holding S2 button(on top of board near SD card socket):

    reboot


## Begin Kamikaze Install
After running the Ubuntu prep and having rebooted we need to run the Kamikaze installing script next.

1. SSH into BeagleBone via USB, password is 'temppwd':

`ssh ubuntu@192.168.7.2`

2. Sudo up to root, password is 'temppwd':

`sudo -i`

3. Connect to internet
 If using standard BeagleBone with ethernet, plug in network cable and wait for link lights.
 If using wireless BeagleBone you will need to connect to the wireless access point:

3.2.1 Turn on wireless adapter:

`ifconfig wlan0 up`

3.2.2 Scan wireless for available access points(essid)

`iwlist wlan0 scanning | grep ESSID:`

3.2.3 Connect to wireless, replace sections within <..> with actual values. If your wireless network does not require a security key, do not enter 'key s:<wireless-password>' at the end of the command:

`iwconfig wlan0 essid <wireless-ssid> key s:<wireless-password>`

3.2.4 Request an DHCP lease:

`dhclient wlan0`

4. Start script to setup and install Kamikaze and related components:

`cd /usr/src/Kamikaze2 && /usr/src/Kamikaze2/make-kamikaze-2.1.sh`

5. This script will run for a while. When it eventually completes you will be prompted again to reboot:

`reboot`


## Create Image onto SD
This will clone the currently running eMMC drive to SD card as a flashable/restorable snapshot.

1. SSH into BeagleBone via USB, password is 'temppwd':

`ssh ubuntu@192.168.7.2`

2. Sudo up to root, password is 'temppwd':

`sudo -i`

3. Make sure you have an SD card that is 4gb or larger inserted into the BeagleBone at this point

4. Run script to make an image of the running eMMC onto SD card:

`/opt/scripts/tools/eMMC/beaglebone-black-make-microSD-flasher-from-eMMC.sh`

5. Once this script completes the BeagleBone will shut down.

6. Eject the SD card to prevent accidentally flashing the eMMC on BeagleBone startup.

7. Press POWER to start the BeagleBone back up.

## Clone Image from SD to Compressed File for Distribution
This will clone the image created on SD card from the previous section to an USB thumb drive.

1. SSH into BeagleBone via USB, password is 'temppwd':

`ssh ubuntu@192.168.7.2`

2. Sudo up to root, password is 'temppwd':

`sudo -i`

3. Make sure you have the SD card inserted from the previous section.

4. Insert a FAT formatted thumb drive into the USB port.

5. Run script to shrink SD partition and generate a compressed distributable image on thumb drive:

`/usr/src/Kamikaze2/generate-image-from-sd.sh`