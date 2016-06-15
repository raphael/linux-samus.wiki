Installing another operating system alongside Chrome OS can be difficult, since Chrome OS enforces a particular partitioning format. If the partition layout is changed, Chrome OS will "repair" itself (i.e., reformat the disk and reinstall itself) upon next boot, which can cause data loss.

To avoid catastrophe, we will adhere to its enforced layout and simply resize the partitions we want to use rather than creating new partitions.

The following guide will produce a booting, up-to-date system that can be customized as desired.


# Install Chrome OS

Follow the instructions listed at [How do I restore ChromeOS after it has been removed?](https://github.com/raphael/linux-samus/wiki/How-do-I-restore-ChromeOS-after-it-has-been-removed%3F) to update firmware, install Chrome OS, and get the disk set up.

# Resize partitions

Use the [Chrome OS partition resize script](https://github.com/ethanmad/chromeos-resize) to allocate more space to the partitions Arch Linux will be using (`KERN-C`, or `/dev/sda6`, which will mount to `/boot`, and `ROOT-C`, or `/dev/sda7`, which will mount to `/`).

# Install your Linux distribution

### Prepare the storage devices

**Arch Linux**: Follow the [Beginner's Guide](https://wiki.archlinux.org/index.php/Beginners%27_guide) until [**Prepare the storage devices**](https://wiki.archlinux.org/index.php/Beginners%27_guide#Prepare_the_storage_devices).

**Gentoo**: Follow [Gentoo Linux amd64 Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Full/Installation) until [Introduction to block devices](https://wiki.gentoo.org/wiki/Handbook:AMD64/Full/Installation#Introduction_to_block_devices)

Check which drive the SSD is (it's usually `/dev/sda`, but it can differ). Replace the `/dev/sdx` with the correct drive where applicable below.

Format the disks.

    # mkfs.ext4 /dev/sdx6
    # mkfs.btrfs /dev/sdx7

`btrfs` is suggested here for its transparent compression, which will allow us to make the most of our small disk space.

Create `/mnt/boot`:

    # mkdir -p /mnt/boot

Then, mount them:

    # mount -o compress=lzo /dev/sdx7 /mnt
    # mount /dev/sdx6 /mnt/boot

And remember to update your `/etc/fstab` with appropriate mount options.

### Installation and configuration

**Arch Linux**: Follow the guide from [**Installation**](https://wiki.archlinux.org/index.php/Beginners%27_guide#Installation) to [**Install a boot loader**](https://wiki.archlinux.org/index.php/Beginners%27_guide#Install_a_boot_loader). Install `grub` with `pacman -S grub`.

**Gentoo**: Install GRUB as normal, but use `grub2-install` instead.

Ensure to install `grub` using the following flags:

    # grub-install --target=i386-pc --force /dev/sdx

Note there is to be no partition number when specifying `/dev/sdx`.

Edit `/etc/default/grub` to look like [so](https://ptpb.pw/SvBj):
* Uncomment `GRUB_TERMINAL_OUTPUT=console`
* Turn off `GRUB_GFX_MODE` (comment out the line enabling it).

Proceed with your installation, reboot, and then [install `linux-samus`](https://github.com/raphael/linux-samus/blob/master/README.md#installation) after setting up a user account.