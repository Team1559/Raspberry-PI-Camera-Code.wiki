If your raspberry pi is abruptly shut down frequently, then you will be corrupting your SD card quite often and booting into emergency mode. Now there are two solutions to this, the permanent solution would be to make your card read only, but if a writable card is a necessary then there is a way that you can uncorrupt your card.

First you need to un-mount your boot disc.

    sudo umount /dev/mmcblk0p2

After you have un-mounted it, you need to scan the disc.

    fsck -fy

Let it go through the scan and then reboot.

    reboot

When it reboots, make sure you do not cancel the scan.