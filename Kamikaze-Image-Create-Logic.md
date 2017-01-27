# Image Creation Logic
This wiki page is intended to explain the overall logic and any gotchas related to Kamikaze image creation.


## Initial BeagleBoard Setup
This section covers the very initial steps of writing out a base clean image to the BeagleBone.

1. Download base image from [HERE](https://rcn-ee.com/rootfs/2017-01-23/microsd/bone-ubuntu-16.04.1-console-armhf-2017-01-23-2gb.img.xz)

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

    dhclient <eth0/wlan0>

## Prepare Base Image
Clone the Kamikaze2 git repo:

    cd /usr/src && git clone --depth 1 http://github.com/goeland86/Kamikaze2.git

or if you want the dev branch:

    cd /usr/src && git clone --branch dev --depth 1 http://github.com/goeland86/Kamikaze2.git

Start a script session to log output and then run the prep_ubuntu.sh script to prepare the base system then exit the script session:

    script /root/prep_ubuntu.log
    cd /usr/src/Kamikaze2 && /usr/src/Kamikaze2/prep_ubuntu.sh
    exit

Reboot after end of script while holding S2 button(on top of board near SD card socket) to make sure we boot off the SD card again and not the onboard eMMC:

    reboot


## Connect to board and internet again
After running the Ubuntu prep and having rebooted we need to run the Kamikaze installing script next.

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

    dhclient <eth0/wlan0>

## Begin Kamikaze Install
Start script session for logging and install Kamikaze and related components:

    script /root/make-kamikaze.log
    cd /usr/src/Kamikaze2 && /usr/src/Kamikaze2/make-kamikaze-2.1.sh
    exit

This script will run for a while. When it eventually completes you will be prompted again to reboot. We are going to shut down instead:

    shutdown -h now

Eject the SD card after powered off to boot off the BBB eMMC instead of SD card.

Press POWER to start the BeagleBone back up.


## Connect to board
This will clone the setup created on SD card from the previous section to an USB thumb drive.

SSH into BeagleBone via USB, password is 'temppwd':

    ssh ubuntu@192.168.7.2

Sudo up to root, password is 'temppwd':

    sudo -i

## Clone Image from SD to Compressed File for Distribution
Insert the SD card that was ejected from the previous section and then insert a FAT formatted thumb drive into the USB port.

Run script to shrink SD partition and generate a compressed distributable image on thumb drive:

    script /root/generate-image-from-sd.log
    /usr/src/Kamikaze2/generate-image-from-sd.sh
    exit

## Finished
From here you can chose to either reboot the board while holding S2 again to flash the newly created image on SD card to the BeagleBone, shut down, or carry on using the BeagleBone like normally(running on whatever setup was present in eMMC).

Remove the FAT formatted thumb drive and you can copy the resulting image from that for distribution to others.