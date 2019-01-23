# WHY
The build process is quite long if run on a BeagleBone Black, and especially runs out of disk space if trying to use onboard eMMC for storage.

While purchasing and setting up an external ARMv7-based device (Raspberry Pi, ODroid, etc.) is a viable solution, it isn't always the most convenient.

Advances with QEMU's ARM support now allow for generating an emulated ARM system on a desktop or laptop machine.
This page is here to help you setup your own ARMv7 virtual environment with QEMU to build Umikaze without extra hardware.

## Requirements
* A recent x86 or x86_64 Linux system (instructions documented for Ubuntu/Debian based distros, YMMV with other bases)
* ~10GB free space
* `sudo` access
* Broadband internet connection

Most of the following instructions were distilled down from what others have posted & documented in multiple places:
Primary source of information: https://translatedcode.wordpress.com/2016/11/03/installing-debian-on-qemus-32-bit-arm-virt-board/
Secondary example of QEMU-based VMs: https://github.com/ljishen/qemu-arm/blob/master/qemu-cortex-a15/docker/Dockerfile

## Getting started
 
First, create a folder where you want to store your VM and run it from.
For this example, assume we're going to base this in `~/qemu_vms/armbian/` (because it's an arm running debian we'll setup).
1. Get the installer files:

`wget -O installer-vmlinuz http://http.us.debian.org/debian/dists/stretch/main/installer-armhf/current/images/netboot/vmlinuz`

`wget -O installer-initrd.gz http://http.us.debian.org/debian/dists/stretch/main/installer-armhf/current/images/netboot/initrd.gz`

2. Create the QEMU virtual disk of an appropriate size (remember you'll end up building an uncompressed image of 4GB):

`qemu-img create -f qcow2 hda.qcow2 10G`

3. Run the Debian installer. This will take a while. Adjust the memory and number of cores you want to allocate in the -m and -smp parameters below. -m will allocate 1024MB of RAM to the VM.

`qemu-system-arm -M virt -m 1024 -cpu cortex-a15 -smp 4 -kernel installer-vmlinuz -initrd installer-initrd.gz -drive if=none,file=hda.qcow2,format=qcow2,id=hd -device virtio-blk-device,drive=hd -netdev user,id=mynet -device virtio-net-device,netdev=mynet -nographic -no-reboot`

The installer will at one point complain that it can't install a bootloader. This is normal and expected. Just accept and continue until you power down the VM.

4. List the kernel & initrd image files in the image:

`$ sudo virt-ls -a hda.qcow2 /boot/`

5. Extract the kernel & initrd image from the VM drive:

`$ virt-copy-out -a hda.qcow2 /boot/vmlinuz-<version>-armmp-lpae /boot/initrd.img-<version>-armmp-lpae .`

6. Start up your cortex-a15 Debian stretch VM:

`qemu-system-arm -M virt -m 2048 -cpu cortex-a15 -smp 8 -kernel vmlinuz-4.9.0-8-armmp-lpae -initrd initrd.img-4.9.0-8-armmp-lpae -append 'root=/dev/vda2' -drive if=none,file=hda.qcow2,format=qcow2,id=hd -device virtio-blk-device,drive=hd -netdev user,id=mynet,hostfwd=tcp:127.0.0.1:5022-:22 -device virtio-net-device,netdev=mynet -nographic
`

This will start the VM without a GUI window in your currently running terminal. You can now login following the root/user you created prior. Be aware that `sudo` is not installed by default on Stretch, so use either `su -` or login as root to setup the accesses and install the extra packages needed.

7. Install the basic tools to build the image:

`apt-get install build-essential git util-linux`

8. Clone the Umikaze repo and start the image building with `sudo`. The `sudo` access is required to be able to mount the loopback device.