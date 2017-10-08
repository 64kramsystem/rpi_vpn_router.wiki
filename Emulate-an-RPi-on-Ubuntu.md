Guide for emulating an RPi on Ubuntu via chroot (terminal only, with networking), attaching a raw disk image (eg. Raspbian).

Install required packages:

    apt install binfmt-support qemu-user-static qemu-system-arm systemd-container

Temporarily disable udev events processing, in order to prevent automount (if configured):

    udevadm control --stop-exec-queue

Mount the image:

    loop_device=$(losetup -f -P --show 2017-09-07-raspbian-stretch-lite.img)
    sleep 5 && mount | grep ^"$loop_device" | awk '{print $1}' | xargs -r umount
    mount "$loop_device"p2 -o rw /mnt

The second line above will reverse automounting, if set, otherwise, it won't do anything.

Some image preparation:

    cp /usr/bin/qemu-arm-static /mnt/usr/bin/
    perl -i -pe 's/^(?!#)/#/' /mnt/etc/ld.so.preload

Chroot!:

    systemd-nspawn -D /mnt bin/bash

The warning `qemu: Unsupported syscall: 384` can be ignored (see https://docs.resin.io/troubleshooting/troubleshooting).

Enjoy chrooting!

After exit, cleanup:

    perl -i -pe 's/^#//' /mnt/etc/ld.so.preload
    shred --random-source=/dev/zero -n 1 -u /mnt/usr/bin/qemu-arm-static

The shred command will overwrite with zeros - if the image is recompressed, it will save the space.

Then unmount:

    mount | grep ^/dev/loop | awk '{print $1}' | xargs -r umount

And restore udev events processing:

    udevadm control --start-exec-queue

Source: https://wiki.debian.org/RaspberryPi/qemu-user-static