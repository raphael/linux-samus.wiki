Installing another operating system alongside Chrome OS can be difficult, since Chrome OS enforces a particular partitioning format. If the partition layout is changed, Chrome OS will "repair" itself (i.e., reformat the disk and reinstall itself) upon next boot, which can cause data loss.

To avoid catastrophe, we will adhere to its enforced layout and simply resize the partitions we want to use rather than creating new partitions.

The following guide will produce a booting, up-to-date system that can be customized as desired.


# Install Chrome OS

Follow the instructions listed at [How do I restore ChromeOS after it has been removed?](https://github.com/raphael/linux-samus/wiki/How-do-I-restore-ChromeOS-after-it-has-been-removed%3F) to update firmware, install Chrome OS, and get the disk set up.

# Resize partitions

Use the [Chrome OS partition resize script](https://github.com/ethanmad/chromeos-resize) to allocate more space to the partitions Arch Linux will be using (`KERN-C`, or `/dev/sda6`, which will mount to `/boot`, and `ROOT-C`, or `/dev/sda7`, which will mount to `/`).

# Installing a specific distribution
[Arch Linux](#install-arch-linux)


## Install Arch Linux

The majority of the following process is as described in the [Arch Linux Beginner's Guide](https://wiki.archlinux.org/index.php/Beginners%27_guide), but there are some additions and deviations we will make. Some are required to boot, while some are preferences made to better the user experience.

### Prepare the storage devices
Follow the Beginner's Guide until [**Prepare the storage devices**](https://wiki.archlinux.org/index.php/Beginners%27_guide#Prepare_the_storage_devices).

Check which drive the SSD is (it's usually `/dev/sda`, but it can differ). Replace the `/dev/sdx` with the correct drive where applicable below.

Format the disks.

    # mkfs.ext4 /dev/sdx6
    # mkfs.btrfs /dev/sdx7

`btrfs` is suggested here for its transparent compression, which will allow us to make the most of our small disk space.

Then, mount them:

    # mount -o compress=lzo /dev/sdx7 /mnt
    # mount /dev/sdx6 /mnt/boot 

### Installation and configuraton

Follow the guide from [**Installation**](https://wiki.archlinux.org/index.php/Beginners%27_guide#Installation) to [**Install a boot loader**](https://wiki.archlinux.org/index.php/Beginners%27_guide#Install_a_boot_loader).

Install `grub`:

    # pacman -S grub
    # grub-install --target=i386-pc /dev/sdx

Edit `/etc/default/grub` to look like [so](https://ptpb.pw/SvBj):
* Uncomment `GRUB_TERMINAL_OUTPUT=console`
* Turn off `GRUB_GFX_MODE` (comment out the line enabling it).

Proceed with the Beginner's Guide, reboot, and then [install `linux-samus`](https://github.com/raphael/linux-samus/blob/master/README.md#installation) after setting up a user account.