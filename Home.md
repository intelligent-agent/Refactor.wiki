Welcome to the Kamikaze2 wiki!

Note: currently just a reminder for me so I don't lose track. Will fill this out for step-by-step instructions when it's not an ungodly hour of the night.

How to build Kamikaze 2.1:

    flash Ubuntu console image
    boot from Ethernet
    change root password
    clone repo
    run prep_ubuntu.sh
    reboot
    run make-kamikaze-2.1.sh
    run BBB-eMMC-to-SD script from /opt/script/tools/eMMC folder
    open /boot/uEnv.txt from SD card, remove uuid entry
    execute SD extraction script