## Introduction

This is a minimalistic approach to creating a binary patch to convert the standard image to the modified version.

For this approach to work in the present form there is a strong assumption: that the diff is composed only of additions.

## Execution

First, check [Emulate an RPi on Ubuntu](Emulate-an-RPi-on-Ubuntu) for the list of packages to install.

Prepare the variables:

    IMAGENAME_REF=2017-09-07-raspbian-stretch-lite.img.bak
    IMAGENAME_WORK=2017-09-07-raspbian-stretch-lite.img
    MOUNT_DIR_REF=/mnt/ref
    MOUNT_DIR_WORK=/mnt/work
    DIFF_FILE=ref_work.diff
    DIFF_PATCH_ARCHIVE=ref_work.tar.xz

Create a working image:

    cp $IMAGENAME_REF $IMAGENAME_WORK
    mkdir $MOUNT_DIR_REF $MOUNT_DIR_WORK

Temporarily disable udev events processing, in order to prevent automount (if configured):

    udevadm control --stop-exec-queue

Mount the image partitions:

    loop_dev_ref=$(losetup -f -P --show $IMAGENAME_REF)
    sleep 1
    mount "$loop_dev_ref"p2 $MOUNT_DIR_REF

    loop_dev_work=$(losetup -f -P --show $IMAGENAME_WORK)
    sleep 1
    mount "$loop_dev_work"p2 $MOUNT_DIR_WORK

Prepare the working image for emulation:

    cp /usr/bin/qemu-arm-static $MOUNT_DIR_WORK/usr/bin/
    perl -i -pe 's/^(?!#)/#/' $MOUNT_DIR_WORK/etc/ld.so.preload

Do the image changes:

    systemd-nspawn -D $MOUNT_DIR_WORK bin/bash
    apt update
    apt install -y openvpn dnsmasq
    apt-get clean
    systemctl enable ssh
    exit

Remove the temporary changes necessary for the emulation:

    perl -i -pe 's/^#//' $MOUNT_DIR_WORK/etc/ld.so.preload
    rm $MOUNT_DIR_WORK/usr/bin/qemu-arm-static
    rm $MOUNT_DIR_WORK/root/.bash_history

Prepare the diff file, review the diff, and create the diff archive:

    # skip the first line; skip the warnings; remove symlink target display; skip last three lines
    rsync -rvncl --delete $MOUNT_DIR_WORK/ $MOUNT_DIR_REF \
      | tail -n +2 | grep -v "skipping non-regular file" | sed 's/ -> .*//' | head -n -3 \
      > $DIFF_FILE

    more $DIFF_FILE # review

    cat $DIFF_FILE | grep -v '^deleting ' | tar c -C $MOUNT_DIR_WORK -T - | pv | xz > $DIFF_PATCH_ARCHIVE

Clean up:

    mount | grep ^/dev/loop | awk '{print $1}' | xargs -r umount
    rm -rf $MOUNT_DIR_REF $MOUNT_DIR_WORK

    rm $IMAGENAME_WORK

And restore udev events processing:

    udevadm control --start-exec-queue
