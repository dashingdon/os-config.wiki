# installation

## 1. Download Gentoo and Boot ISO Image

To kickstart this guide, head over to the [Gentoo Download page](https://www.gentoo.org/downloads/) and grab the last released LiveGUI ISO image.

With the Live image downloaded, reach out for your USB drive and use a tool such as Rufus to make a bootable medium from the ISO images or [use popular USB creator tools](https://www.tecmint.com/linux-bootable-usb-creators/) to create a bootable USB medium from an ISO file.
eclean-kernel -n 1
Next, plug the USB drive into your PC and restart. Be sure to configure the BIOS and set the bootable medium to the highest boot priority. Once the system boots, this is what you will see on the screen. The first option comes pre-selected. So hit ENTER.

<img width="720" height="400" alt="image" src="https://github.com/user-attachments/assets/0c5225a6-dbf3-4231-a73b-2ca120242b7a" />


Thereafter, you’ll get a barrage of boot messages on your screen.

<img width="797" height="600" alt="image" src="https://github.com/user-attachments/assets/986e0930-13e6-4b62-a737-1f21db59fccd" />


Finally, the Live GUI screen will come into view.

<img width="792" height="605" alt="image" src="https://github.com/user-attachments/assets/2848229e-04e6-443e-beec-3faf12435a1f" />


## 2. Configure Networking in Gentoo

If your system is already plugged into a network running a DHCP server using an Ethernet card, chances are that automatic network configuration has been set.

In this case, the active network interface has acquired a valid IP address from the DHCP server. If that’s the case, you’ll be able to run [common network commands](https://www.tecmint.com/linux-networking-commands/) such as [ping](https://www.tecmint.com/ping-command/), [ip](https://www.tecmint.com/ip-command-examples/), [ifconfig](https://www.tecmint.com/ifconfig-command-examples/), and [ssh](https://www.tecmint.com/ssh-command-usage/) to mention a few.

In our case, the system has automatically acquired an IP address from the network via DHCP. To get started with working on the command line, switch to the root user.

`sudo su`

To check the IP address, we will run the command:

`ip addr`

From the output, you can see that the active interface (enp0s3) has obtained the IP 192.168.2.110 with a /24 CIDR.

<img width="795" height="362" alt="image" src="https://github.com/user-attachments/assets/dc46ce58-c649-45f3-8c35-e895c88a4b2a" />


You can check for internet connectivity using the ping command as follows.

`ping -c 4 google.com`

From the output, you can see that we get a positive reply from Google’s DNS.

<img width="795" height="327" alt="image" src="https://github.com/user-attachments/assets/da81d4db-50e3-41e4-bcd1-b8f4e10188cd" />


## 3. Create Disk Partitions and Filesystems

The next step is to configure disk partitions and file systems. You can view the current partition layout using the [fdisk command](https://www.tecmint.com/fdisk-commands-to-manage-linux-disk-partitions/) as shown.

`fdisk /dev/sda`

From the output, we have a system with a hard disk of 42.83GB.

<img width="678" height="340" alt="image" src="https://github.com/user-attachments/assets/9aaabc88-a45b-47bf-8001-267fe0e24cc6" />


You can configure your hard drive with either MBR for BIOS (Legacy Boot) configuration or GPT for UEFI.

In this guide, we will opt to create disk partitions with MBR for BIOS configuration.

Here is the disk partition layout.

```
/dev/sda1	1G	boot
/dev/sda2 	4G	swap space
/dev/sda3	37G	Root partition
```

### Create Boot Partition

To create the boot partition, type 'n' for the new partition. Then type 'p' to select the primary partition. Next, type 1 to specify the partition number. Alternatively, you can press ENTER since this is automatically selected for you. Hit ENTER when prompted for the First Sector.

Next, specify the disk size by prepending it with a (+) sign followed by the numeric size followed by 'G' for Gigabytes. You will get a confirmation that a new Linux partition has been created with the disk size specified.

<img width="799" height="257" alt="image" src="https://github.com/user-attachments/assets/e75ab165-ff4a-45cb-9dd4-495118581e9b" />


### Create Swap Space

To configure the swap space, repeat the same steps up to the first sector. Next, specify the disk size as +4G and hit ENTER.

Since the partition type created is of type ‘Linux‘, press 't' to change this to a different one. Provide the partition number (In this case '2') and then provide the code that corresponds to Swap (In this case 82).

NOTE: You can view all the partition types by typing 'L'.

<img width="788" height="343" alt="image" src="https://github.com/user-attachments/assets/42b598d2-33c7-4196-8fb2-12c15a310fbe" />


### Create Root Partition

For the root partition, specify the partition number as '3' or simply press ENTER to accept the default number (3), define the disk size (in this case +37G), and hit ENTER.

<img width="798" height="250" alt="image" src="https://github.com/user-attachments/assets/b4b0bbe6-72d9-4221-89f0-d57776b1d3ae" />


To view the partitions created, type 'p' and press ENTER. If you are satisfied with the partitions made, type 'w' and hit ENTER to save the disk partitions permanently.

<img width="797" height="424" alt="image" src="https://github.com/user-attachments/assets/20e3b0d4-d792-4a5d-bdca-0519d069c877" />


After the partitions are created, the next step is to format them into the appropriate filesystems.

Linux supports a wide range of filesystems, some of which are only suited for specific purposes. Stable filesystems for amd64 systems include Ext3, Ext4, BTRFS, XFS, ZFS and ReiserFS.

For the /boot partition, we will format it as an EXT4 filesystem.

`mkfs.ext4 /dev/sda1`

<img width="637" height="220" alt="image" src="https://github.com/user-attachments/assets/249a0359-1775-4a22-a2f0-d69b2a95fe53" />


To set up the swap partition, use the mkswap command as shown.

`mkswap /dev/sda2`

Then activate it using the swapon command.

`swapon /dev/sda2`

<img width="609" height="137" alt="image" src="https://github.com/user-attachments/assets/2239b432-e55a-4980-a2ad-d2e816b3a5cd" />


Lastly, format the root partition as an EXT4 filesystem.

`mkfs.ext4 /dev/sda3`

<img width="706" height="231" alt="image" src="https://github.com/user-attachments/assets/d4c4c1c6-37fc-43fb-8dc2-81a9592a711a" />


## 4. Mount the Root Partition

The next step is to mount the root partition. But first, let’s create a mount point for the partition.

`mkdir --parents /mnt/gentoo`

The --parents option creates parent directories. Next, mount the partition using the command as shown.

```
mount /dev/sda3 /mnt/gentoo
mount /dev/nvme0n1p3 /mnt/gentoo
```

<img width="593" height="140" alt="image" src="https://github.com/user-attachments/assets/d03a1867-89fe-4d3e-b2b2-c6b0defcd9d9" />


## 5. Configure Date and Time

Before installing Gentoo, ensure that the time and date settings are correct. To check the current date and time, run the date command.

`date`

If the date displayed is more than a few minutes off than what is expected, update the time automatically using the chronyd command-line utility.

`chronyd -q`

The command will rectify any existing time skew found. When you run the command again, you will notice that the time skew will be about 0.01 of a second which is a very slim difference that is not likely to impact any system processes or operations.

<img width="797" height="445" alt="image" src="https://github.com/user-attachments/assets/f7c39379-ece9-46da-900c-2d9126410521" />


## 6. Download and Extract Gentoo Stage 3 Tarball File

A stage 3 tarball in Gentoo is simply an archive that ships with a profile-specific minimal Gentoo environment.

Downloading and decompressing the tarball file yields crucial system-wide directories such as /usr, /etc, /dev, /bin, /lib, /proc, /var, and many others which provide an almost complete functional system.

The only important parts that will be missing (and which will be installed in the second part of this guide) are the kernel and the bootloader.

To get started with extracting a stage 3 tarball file, navigate to the root directory.

`cd /mnt/gentoo `

Run the command below to navigate to the Gentoo Mirror list

`links https://www.gentoo.org/downloads/mirrors/`

Select your preferred Country mirror, and hit ENTER.

<img width="798" height="468" alt="image" src="https://github.com/user-attachments/assets/14d7856b-8ffb-4da1-9e10-abb633d3d241" />


Next, navigate to the ‘Releases‘ section.

<img width="796" height="394" alt="image" src="https://github.com/user-attachments/assets/53f95e41-fe33-4113-9c91-1b2e944d9b36" />


Select the ‘amd64’ architecture option.

<img width="712" height="414" alt="image" src="https://github.com/user-attachments/assets/4c5615fb-0c61-466a-8104-7770cb266a09" />


Next, select the `autobuilds` option.

<img width="800" height="303" alt="image" src="https://github.com/user-attachments/assets/5cfae107-1abc-4537-a6a6-58ed10c109e8" />


Next, select the stage3 desktop systemd option since we are running a GUI system.

<img width="798" height="461" alt="image" src="https://github.com/user-attachments/assets/cea7b0f2-144f-4b11-ab70-7cd72b15b8cf" />


Navigate to the stage3 tarball file and hit ENTER to download it.

<img width="798" height="466" alt="image" src="https://github.com/user-attachments/assets/a8e08488-cefd-4309-9633-cac3b84cbb00" />


Choose the ‘Save’ option on the pop-up dialogue that appears.

<img width="798" height="475" alt="image" src="https://github.com/user-attachments/assets/bbe485c8-2ceb-4229-afcb-da5dcdde8eb7" />


Confirm the name of the file and press ENTER.

<img width="797" height="254" alt="image" src="https://github.com/user-attachments/assets/afa58fec-aa51-408b-8c93-00e91d944165" />


The download will start and a progress bar will indicate the download progress. This might take a while depending on the internet speed.

<img width="806" height="410" alt="image" src="https://github.com/user-attachments/assets/462d7365-e024-44e6-827d-0d13dd41fdb2" />


Once the download completes, select `Yes` to exit from the Gentoo Mirrors command-line interface.

<img width="798" height="374" alt="image" src="https://github.com/user-attachments/assets/43dddbb0-6ced-496e-8b46-0768f68c1cb0" />


Finally, unpack the downloaded stage tarball file to the system.

`tar xpvf stage3-*.tar.xz --xattrs-include='*.*' --numeric-owner`

Once extracted, you will see additional system directories as shown.

<img width="794" height="161" alt="image" src="https://github.com/user-attachments/assets/4f146e14-5d6b-4f0d-933f-b491524cf2c7" />


## 7. Configure Gentoo Installation

The make.conf file contains system variables that determine how the system runs. Portage references this file and determines runtime behavior based on the values specified.

You can optimize the system by making a few adjustments to the file. To access the file, use the [nano command-line editor](https://www.tecmint.com/learn-nano-text-editor-in-linux/).

`nano /mnt/gentoo/etc/portage/make.conf`

The CFLAGS and CXXFLAGS variables define the optimization flags for GCC, C, and C++ compilers respectively.

These are already defined as shown below.

<img width="623" height="450" alt="image" src="https://github.com/user-attachments/assets/3aa60272-2d99-4cc5-bf22-ab72bb67b62c" />


For maximum performance, you need to optimize these flags for each application separately.

## 8. Selecting Gentoo Mirrors

It’s recommended to select a fast mirror to necessitate a faster download of the Gentoo source code. The most convenient approach is to browse the Gentoo mirror list and search for a mirror (or mirrors) closest to the system’s physical location.

A tool called mirrorselect provides a user-friendly and intuitive text interface to help you quickly select your preferred mirror. To launch it, run the following command, which will append the selected mirror to the make.conf file.

`mirrorselect -i -o >> /mnt/gentoo/etc/portage/make.conf`

On your screen, you should see the following text user interface.

For now, the default values will work just fine so we won’t make any changes. For optimizations, check out the [Gentoo GCC documentation](https://wiki.gentoo.org/wiki/GCC_optimization) Wiki.

<img width="805" height="486" alt="image" src="https://github.com/user-attachments/assets/b614f7e0-2575-4038-a0d3-53aeb7e656b9" />


Scroll up and down using the arrow keys and hit ENTER on your preferred mirror.

## 9. Configure Gentoo Ebuild Repository

Equally important is to configure the Gentoo ebuild repository, which is defined in the /etc/portage/repos.conf/gentoo.conf configuration file that contains sync information responsible for updating the package repository or set of ebuild and related files that ship with information portage required to download and install packages.

So first, create the repos.conf file using[ the mkdir command](https://www.tecmint.com/mkdir-command-examples/).

`mkdir --parents /mnt/gentoo/etc/portage/repos.conf`

Next, copy the Gentoo repository configuration file provided by Gentoo to the just-created repos.conf file.

`cp /mnt/gentoo/usr/share/portage/config/repos.conf /mnt/gentoo/etc/portage/repos.conf/gentoo.conf`

## 10. Copy DNS Information

Before entering the new environment, you must copy the DNS information specified in the /etc/resolv.conf file. This is a DNF resolver file that translates domain names to IP addresses by [querying the Domain Name Server (DNS)](https://www.tecmint.com/dig-command-examples/).

Copying this file is crucial to ensure networking works upon entering a new environment.

`cp --dereference /etc/resolv.conf /mnt/gentoo/etc/`

## 11. Mounting File Systems

In the next step, we will switch to the new Gentoo environment. Before we do so, we need to make the following filesystems available: /proc, /sys, /run, and /dev.

So, run the following commands to mount the filesystems

For /proc

`mount --types proc /proc /mnt/gentoo/proc`

For /sys

```
mount --rbind /sys /mnt/gentoo/sys
mount --make-rslave /mnt/gentoo/sys
```

For /dev

```
mount --rbind /dev /mnt/gentoo/dev
mount --make-rslave /mnt/gentoo/dev
```

For /run

```
mount --bind /run /mnt/gentoo/run
mount --make-slave /mnt/gentoo/run
```

The --make-rslave flag is required for systemd support later in the installation.

<img width="794" height="308" alt="image" src="https://github.com/user-attachments/assets/b06ada59-8934-415c-92e3-e7b2d26d8c2b" />


Some distributions make /dev/shm a symbolic link to /run/shm/ which, after entering the new environment, becomes invalid. Therefore we need to make /dev/shm/ a proper tmpfs beforehand as shown.

```
test -L /dev/shm && rm /dev/shm && mkdir /dev/shm
mount --types tmpfs --options nosuid,nodev,noexec shm /dev/shm
```

## 12. Switching to New Gentoo Installation Environment

With all partitions mounted and initialized, and the base environment installed, it is time to switch to the new Gentoo installation environment. We are going to achieve this by chrooting into it.

This implies that the session will change its root from the current installation environment (Usually a bootable USB drive or CD) to the installation system that includes the just created and mounted partitions.

Chrooting involves three main steps:

- The root location is switched from `/` (on the installation medium) to `/mnt/gentoo/` (on the partitions) using the chroot command.
- Settings in `/etc/profile` are reloaded in memory using the source command.
- The primary prompt changes, letting us know that the current session is inside a chroot environment.

So, run the following commands, in order of appearance.

```
chroot /mnt/gentoo /bin/bash
source /etc/profile
export PS1="(chroot) ${PS1}"
```

<img width="730" height="200" alt="image" src="https://github.com/user-attachments/assets/bd004dcf-b657-4559-8b85-0c8a442e7f6a" />


With the new environment in place, the next step is to mount the correct partition for the bootloader. For the BIOS/Legacy system that we created, we will mount the first partition, `/dev/sda1` to the `/boot` mount point.

```
mount /dev/sda1  /boot
mount /dev/nvme0n1p1 /boot
```

## 13. Installing a Gentoo ebuild Repository Snapshot

Moving on, you need to install a snapshot of the Gentoo ebuild repository. This contains a set of files that inform portage about the available software titles, the profiles a systems administrator can select, etc.

To do so, invoke the emerge-webrsync command as shown.

`emerge-webrsync`

<img width="799" height="298" alt="image" src="https://github.com/user-attachments/assets/c288fe81-58a0-453c-a52c-32e2340d7fc4" />


The command fetches the latest snapshot from one of Gentoo’s mirrors and installs it on your system. The snapshot is usually released on a daily basis from Gentoo. If there’s a need to update the repository, you can do so using the command:

`emerge --sync`

## 14. Reading News Items

News items provide a way of pushing critical messages to users via the ebuild repository. Sometimes, you might encounter a message on the terminal as shown.

- IMPORTANT: 1 news item needs reading for repository 'gentoo'.
- Use eselect news to read news items.
  The eselect utility allows the users to read these critical messages from a common management interface for system administration.

To list news items, run the command:

`eselect news list`

<img width="795" height="172" alt="image" src="https://github.com/user-attachments/assets/891459a9-c6bf-417e-834e-e9b23c56001e" />


To read the news items, run:

`eselect news read`

You can remove news items that have been read and won’t be re-read as shown.

`eselect news purge`

For more command-line options for the news reader, run the command

`man news.eselect`

## 15. Selecting Gentoo Profile

A profile is a foundation for any Gentoo system. It specifies a range of package versions to be used as well as default values for important variables such as CFLAGS. These settings are constantly maintained by Gentoo’s Portage developers.

To get a list of available profiles, run the command:

`eselect profile list`

<img width="799" height="245" alt="image" src="https://github.com/user-attachments/assets/9744c84c-e722-4a0f-be81-c767a8063535" />


Once you’ve viewed the available profiles for the amd64 architecture, select the preferred option as shown. In our case, we will select the profile for the KDE systemd as shown.

`eselect profile set 10`

## 16. Configure Gentoo Timezone

The next step is to configure time zones, which are usually stored in the `/usr/share/zoneinfo` directory. You can use the [ls command](https://www.tecmint.com/ls-command-in-linux/) to have a glance at all the time zones as shown.

`ls /usr/share/zoneinfo`

To set the timezone (for systemd systems), create a symbolic link of your preferred timezone to the /etc/localtime path as shown

`ln -sf ../usr/share/zoneinfo/Europe/Paris /etc/localtime`

Your system’s date and time should be in sync with the preferred timezone.

## 17. Configure Gentoo Locales

Next up is the configuration of locales, which specify the language that you will use to interact with the system and also time and date formats. They are case-sensitive and should be represented as they are.

Supported system locales must be defined in the `/etc/locale.gen` file.

`nano /etc/locale.gen`

To specify locales, add your preferred locale. Below are the locales for US English with UTF-8 format.

```
en_US ISO-8859-1
en_US.UTF-8 UTF-8
```

Save and exit, then generate the locales.

`locale-gen`

Now reload the environment to persist the changes.

`env-update && source /etc/profile && export PS1="(chroot) ${PS1}"`

## 17.1 installing firmware

```
emerge -pavuDN @world
emerge -pavuDN sys-kernel/linux-firmware sys-firmware/intel-microcode
```

## 18. Installing Kernel on Gentoo

```
# /etc/portage/package.use/installkernel
sys-kernel/installkernel dracut grub

emerge -pav sys-kernel/installkernel

emerge -pav sys-kernel/gentoo-kernel
# OR, for the bin kernel:
emerge -pav sys-kernel/gentoo-kernel-bin

# /etc/portage/make.conf
USE="dist-kernel"

# /etc/portage/package.accept_keywords/kernel
virtual/dist-kernel ~amd64
sys-kernel/gentoo-kernel ~amd64
sys-kernel/gentoo-sources ~amd64

```

<details>
<summary> kernel sources </summary>

Gentoo provide several kernel sources. Please read http://www.gentoo.org/doc/en/gentoo-kernel.xml for more information.

We are going to use the gentoo-sources.

`emerge gentoo-sources`

It would automatically create a symbolic link `/usr/src/linux` pointing to you kernel source directory in `/usr/src`.

If no `/usr/src/linux`, create using symlink `ln -sf /usr/src/<latest-kernel-src> /usr/src/linux`

`cd /usr/src/linux`

Now you can manually configure the kernel by running:

`make menuconfig`

When done with configuring save the settings and exit(accept default if you are beginner). Now, compile the kernel:

`make -j5 && make modules_install`

(-j5 because I have 4 cores in my processor. It is number of CPU+1, so if u have a dual core machine use -j3)

Copy the compiled image to `/boot`.

`cp arch/x86_64/boot/bzImage /boot/kernel-my_kernel_version-gentoo`

NOTE: The folder `x86_64` exists on an Intel 64bit machine. Just use `ls arch/` (without the quotes) to see the folder name.

Now, if you wish(it is most likely that you need it) to install an initramfs:

```
emerge genkernel
genkernel --install initramfs
```

Or, you can use genkernel to compile the kernel for you:

```
emerge genkernel
genkernel all
```

Finally check if you have the kernel image as well as the `initramfs` installed:

`ls /boot`

Once completed you can list the kernel installed as shown.

`eselect kernel list`

<img width="798" height="101" alt="image" src="https://github.com/user-attachments/assets/23338a5e-b6c2-4844-9fd4-13ff3888bfdc" />


To set the kernel as the active one, run the following command. This also creates a symbolic link in the `/usr/src/linux` directory.

`eselect kernel set 1`

<img width="798" height="119" alt="image" src="https://github.com/user-attachments/assets/7faa7976-4c73-4ed3-ad35-a399ca8d1b3a" />


</details>

## 19. Creating eth0 Symbolic Link

<details>

```
cd /etc/init.d
ln -s net.lo net.eth0
```

</details>

## 20. Setup the root Password

`passwd`

## 21. Configure `/etc/fstab` File

<details>
<summary> manual way </summary>
With the kernel already in place, the remaining steps will involve configuring basic system settings. In this step, we will configure the `/etc/fstab` file to automatically mount the system partitions created in the first part of this installation guide.

Therefore, open the `/etc/fstab` file using the nano editor.

`sudo nano /etc/fstab`

Add the following entries to specify the partitions, mount point, and filesystem types.

```
/dev/sda1  /boot     ext4 	defaults		0 2
/dev/sda2  none      swap   sw            		0 0
/dev/sda3  /         ext4	defaults,noatime       0 1
/dev/cdrom  /mnt/cdrom   auto  noauto,user         0 0
```

Save the changes and exit the file.

</details>

#

```
# Alternate way

emerge -pav sys-fs/genfstab
genfstab -L / >> /etc/fstab
cat /etc/fstab
```

## 22. Configure System Hostname

Next up, configure a hostname, which will be used to identify the system in a local area network. To do so, run the command below where gentoo is the hostname in this case.

`echo gentoo > /etc/hostname`

To confirm the hostname set, run the hostname command

`hostname`

## 22.1 setup network manager

```
emerge -pav net-misc/dhcpcd net-misc/networkmanager

systemctl enable dhcpcd
systemctl enable NetworkManager
```

## 22.2 systemd configuration

```
# systemd-firstboot --prompt

systemd-machine-id-setup
systemctl preset-all --preset-mode=enable-only
timedatectl
systemctl enable systemd-timesyncd
```

## 23. Configure /etc/hosts File

<details>

Setting up a `hostname` is not enough. You need to configure the `/etc/hosts` file to enable hostname resolution.

`nano /etc/hosts`

Add the following lines.

This defines the current system and must be set
127.0.0.1 localhost

Optional definition of other systems on the network
192.168.0.99 gentoo

</details>

## 24. Install Additional Services/essential tools

Some additional services will come in handy when installed, these include `mlocate` used for updating the locate database, `chrony` for automatically synching system date and time, `dhcpcd` for automatic IP addressing, and `cronie` for automating cron jobs.

To install them run:

```
emerge -pavuDN sys-apps/plocate net-misc/chrony sys-process/cronie xterm nm-applet micro kitty dev-vcs/git app-crypt/gnupg app-admin/sudo app-text/tree app-portage/eix gentoolkit app-admin/eclean-kernel xorg-server lightdm x11-misc/xclip xprop i3 i3status sys-boot/systemd-boot
```

Then enable the services to run on system boot, including SSH.

```
systemctl enable cronie
systemctl enable sshd
systemctl enable chronyd.service
```

## 25. Install Bootloader

Create and edit configuration:

```
emerge -pav sys-boot/grub
grub-mkconfig -o /boot/grub/grub.cfg
nano /boot/grub/grub.cfg

#Finally install grub on MBR:

grub-install /dev/sda
```

for EFI systems, check grub install section uder EFI

## 25.1 run fixes

- Run `libtool --finish /usr/lib64`

## 26. Rebooting the System

The Gentoo base system alongside everything required to run the system in now installed. The only thing remaining is to reboot and start using the system.

So, exit the chrooted environment and unmount all the mounted partitions.

```
exit
cd
umount -l /mnt/gentoo/dev{/shm,/pts,}
umount -R /mnt/gentoo
```

Then reboot the system.

`reboot`

Upon rebooting, you will find the following GRUB menu. Hit ENTER to continue.

<img width="642" height="480" alt="image" src="https://github.com/user-attachments/assets/eaed9ed9-8ad3-43c4-b1ec-6c63eaa60fd6" />


## 27. Create user account

```
# username sadmin

useradd -m -G users,wheel,audio,video,usb -s /bin/bash sadmin
passwd sadmin

emerge -pav app-admin/sudo
sudo visudo # uncomment the line that says "%wheel ALL=(ALL:ALL) ALL" and add
sadmin ALL=(ALL:ALL) ALL or
sadmin ALL=(ALL) NOPASSWD:ALL
```

# EFI Install

## Creating the EFI System Partition (ESP)

```
Command (m for help):n
Partition number (1-128, default 1): 1
First sector (2048-1953525134, default 2048):
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-1953525134, default 1953523711): +1G

Created a new partition 1 of type 'Linux filesystem' and of size 1 GiB.
Partition #1 contains a vfat signature.

Do you want to remove the signature? [Y]es/[N]o: Y
The signature will be removed by a write command.

Command (m for help):t
Selected partition 1
Partition type or alias (type L to list all): 1
Changed type of partition 'Linux filesystem' to 'EFI System'.

filesystem
mkfs.vfat -F 32 /dev/sda1
mkfs.vfat -F 32 /dev/nvme0n1p1
```

## Creating the swap partition

```
Command (m for help):n
Partition number (2-128, default 2):
First sector (2099200-1953525134, default 2099200):
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2099200-1953525134, default 1953523711): +4G

Created a new partition 2 of type 'Linux filesystem' and of size 4 GiB.

Command (m for help):t
Partition number (1,2, default 2): 2
Partition type or alias (type L to list all): 19

Changed type of partition 'Linux filesystem' to 'Linux swap'.

filesystem enable swap
mkswap /dev/sda2
swapon /dev/sda2

mkswap /dev/nvme0n1p2
swapon /dev/nvme0n1p2
```

## Creating the root partition

```
Command (m for help):n
Partition number (3-128, default 3): 3
First sector (10487808-1953525134, default 10487808):
Last sector, +/-sectors or +/-size{K,M,G,T,P} (10487808-1953525134, default 1953523711):

Created a new partition 3 of type 'Linux filesystem' and of size 926.5 GiB..

Command(m for help):t
Partition number (1-3, default 3): 3
Partition type or alias (type L to list all): 23

Changed type of partition 'Linux filesystem' to 'Linux root (x86-64)'

filesystem
mkfs.ext4 /dev/sda3
mkfs.ext4 /dev/nvme0n1p3
```

## Creating the boot partition

```
Command (m for help):n
Partition number (4-128, default 4): 4
First sector (10487808-1953525134, default 10487808):
Last sector, +/-sectors or +/-size{K,M,G,T,P} (10487808-1953525134, default 1953523711):

Created a new partition 4 of type 'Linux filesystem' and of size 1.5 GiB..

Command(m for help):t
Partition number (1-4, default 4): 4
Partition type or alias (type L to list all): 20

Changed type of partition 'Linux filesystem' to 'Linux root (x86-64)'

filesystem
mkfs.ext4 /dev/sda4
mkfs.ext4 /dev/nvme0n1p4
```

## review the layout and save

```
Command (m for help):p
Disk /dev/sda: 931.51 GiB, 1000204886016 bytes, 1953525168 sectors
Disk model: HGST HTS721010A9
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: gpt
Disk identifier: 3E56EE74-0571-462B-A992-9872E3855D75

Device        Start        End    Sectors   Size Type
/dev/sda1      2048    2099199    2097152     1G EFI System
/dev/sda2   2099200   10487807    8388608     4G Linux swap
/dev/sda3  10487808 1953523711 1943035904 926.5G Linux root (x86-64)

Filesystem/RAID signature on partition 1 will be wiped.

Command (m for help):w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.

```

## installation

- create EFI partition

  - `mkdir -p /mnt/gentoo/boot/efi`

- nano /etc/portage/package.use/package.use

```
sys-kernel/installkernel dracut grub efistub systemd-boot
sys-apps/systemd boot
sys-apps/fwupd nvme synaptics uefi gnutls
```

- map drives

```
mount /dev/nvme0n1p3 /mnt/gentoo
swapon /dev/nvme0n1p2
mount /dev/nvme0n1p4 /mnt/gentoo/boot

mkdir -p /mnt/gentoo/boot/efi
mount /dev/nvme0n1p1 /mnt/gentoo/boot/efi

cd /mnt/gentoo
lsblk
```

- mount runtime filesystem and chroot
  - Check chroot section

## grub install

```
#emerge --ask --verbose sys-boot/grub sys-boot/uefi-mkconfig

# for sda drive
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=gentoo

# for nvme drives
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=gentoo

grub-mkconfig -o /boot/grub/grub.cfg
#uefi-mkconfig
#bootctl update

# enable service
#systemctl enable kernel-bootcfg-boot-successful
```

OR

<details>

```
emerge --deselect sys-kernel/gentoo-kernel-bin
emerge --ask --depclean
emerge --ask --verbose --depclean sys-kernel/gentoo-kernel-bin
emerge --ask sys-kernel/gentoo-kernel-bin
emerge --ask @module-rebuild
mount /dev/nvme0n1p1 /boot/efi
emerge sys-kernel/linux-firmware
emerge --ask sys-kernel/gentoo-kernel-bin
grub-install --efi-directory=/efi
grub-mkconfig -o /boot/grub/grub.cfg

```

</details>

## fstab

```
/dev/sda1   /boot        vfat    defaults     0 2
/dev/sda2   none         swap    sw                   0 0
/dev/sda3   /            xfs    defaults,noatime              0 1
```

# source _[credits]_

- https://www.tecmint.com/gentoo-linux-installation-guide/
- https://www.tecmint.com/gentoo-linux-installation-guide-part-2/
- https://www.unixmen.com/a-beginners-guide-to-install-gentoo/
- https://gist.github.com/andrewward2001/bfe2f296d6486d2d4892c6de5587db1b
- https://forums.gentoo.org/viewtopic-t-1172044-start-0.html

# installed packages

<details>
  <summary>gentoo packages</summary>

  - `grep -vE '^(#|@|$)' /var/lib/portage/world | sort > using-world-file.txt`
  - fish shell function `w2e`
  - use `w2e > ~/documents/latest.txt`

  ```
  sudo emerge -pav \
    app-admin/eclean-kernel \
    app-admin/sudo \
    app-crypt/gnupg \
    app-editors/micro \
    app-editors/nano \
    app-editors/vscode \
    app-eselect/eselect-repository \
    app-laptop/thinkfan \
    app-misc/brightnessctl \
    app-misc/colordiff \
    app-misc/fastfetch \
    app-misc/nwg-look \
    app-portage/cpuid2cpuflags \
    app-portage/eix \
    app-portage/gentoolkit \
    app-shells/fish \
    app-shells/fzf \
    app-text/evince \
    app-text/tree \
    dev-libs/libinput \
    dev-util/github-cli \
    dev-util/rocm-smi \
    dev-vcs/git \
    gnome-extra/nm-applet \
    gui-apps/hyprpaper \
    gui-apps/waybar \
    gui-apps/wl-clipboard \
    gui-apps/wofi \
    gui-wm/hyprland \
    lxde-base/lxappearance \
    media-fonts/lohit-devanagari \
    media-fonts/lohit-marathi \
    media-gfx/chafa \
    media-gfx/flameshot \
    media-libs/libva-intel-media-driver \
    media-libs/mesa \
    media-sound/alsa-utils \
    media-sound/pasystray \
    media-video/ffmpeg \
    media-video/mpv \
    media-video/pipewire \
    media-video/vlc \
    net-misc/chrony \
    net-misc/dhcpcd \
    net-misc/networkmanager \
    net-misc/yt-dlp \
    net-wireless/blueman \
    sys-apps/dmidecode \
    sys-apps/fwupd \
    sys-apps/inxi \
    sys-apps/lm-sensors \
    sys-apps/lsd \
    sys-apps/plocate \
    sys-auth/rtkit \
    sys-boot/grub \
    sys-firmware/intel-microcode \
    sys-firmware/sof-firmware \
    sys-fs/duf \
    sys-fs/genfstab \
    sys-fs/ncdu \
    sys-kernel/genkernel \
    sys-kernel/gentoo-kernel-bin \
    sys-kernel/linux-firmware \
    sys-power/powertop \
    sys-process/btop \
    sys-process/cronie \
    sys-process/nvtop \
    www-client/firefox-bin \
    www-client/google-chrome \
    www-client/lynx \
    www-client/vivaldi \
    x11-apps/mesa-progs \
    x11-apps/xclipboard \
    x11-apps/xdpyinfo \
    x11-apps/xev \
    x11-apps/xprop \
    x11-apps/xrandr \
    x11-base/xorg-server \
    x11-drivers/nvidia-drivers \
    x11-drivers/xf86-input-libinput \
    x11-misc/i3status \
    x11-misc/libinput-gestures \
    x11-misc/nitrogen \
    x11-misc/pcmanfm \
    x11-misc/picom \
    x11-misc/prime-run \
    x11-misc/rofi \
    x11-misc/sddm \
    x11-misc/silent-sddm-theme \
    x11-misc/xclip \
    x11-terms/kitty \
    x11-terms/xterm \
    x11-themes/gentoo10-backgrounds \
    x11-themes/gnome-backgrounds \
    x11-themes/verne-backgrounds \
    x11-wm/i3

  ```

</details>

#

# nvidia drivers

  - update make.conf with video cards support. ensure opengl and vulkan use flags are enabled
    `VIDEO_CARDS=“intel nvidia”`
  - ensure `sudo gpasswd -a sadmin video`
  - check available video cards `lspci -k | grep -i vga`
  - test the card `sudo glxinfo | grep direct` should return `direct rendering: yes` 
    - if glxinfo is not available, install `mesa-progs`
    - install `nvtop`
    - check `nvidia-smi`
    - `sudo emerge -v sys-firmware/intel-microcode media-libs/libva-intel-media-driver nvidia-drivers mesa prime-run app-portage/cpuid2cpuflags`
	- after each nvidia-driver update

	  ```
	  sudo emerge @preserved-rebuild
	  sudo emerge @module-rebuild
	  sudo dracut --regenerate-all --force
	  ```
	  
  - only after changing nvidia.conf `sudo genkernel --install initramfs`
  - `sudo grub-mkconfig -o /boot/grub/grub.cfg`

## sleep issues (for NVIDIA GeForce RTX 3080 Mobile / Max-Q 8GB/16GB [Discrete])
  - create `10-nvidia.conf` in folders
    - `/etc/systemd/system/systemd-hibernate.service.d/`
    - `/etc/systemd/system/systemd-suspend.service.d/`
    - with content

      ```
	  [Service]
	  Environment="SYSTEMD_SLEEP_FREEZE_USER_SESSIONS=false"
      ```
      
  - `/etc/modprobe.d/nvidia.conf`
	- uncomment `options nvidia-drm fbdev=0
	`	        
# packages

```
emerge --ask conf-update cfg-update xxdiff gnutls app-crypt/gnupg \
             kde-plasma/plasma-meta kitty app-admin/sudo app-text/tree \
             app-portage/eix sys-firmware/intel-microcode ncdu inxi \
             gentoolkit app-admin/eclean-kernel sys-apps/usbutils nfs-utils \
             app-portage/pycargoebuild x11-misc/xclip media-libs/openal bind-tools 
```

# learnings

- no network. check service `systemctl status dhcpcd.service` and probe using `dhcpcd eth0`
- `/etc/resolve.conf` ==> gateway or DNS address (eg. `nameserver 192.168.1.1` )
- for network cli `sudo nmcli --ask dev wifi connect <SSID>`
- ```
  `systemctl disable systemd-resolve.service` disable systemd-resolve if enabled

  # fix portgage not connecting to internet but internt is active

  sudo unlink /etc/resolv.conf
  sudo ln -s /run/systemd/resolve/resolv.conf /etc/resolv.conf
  ls -l /etc/resolv.conf
  sudo reboot
  ```

- create user after installing `plasma-meta` package. use `visudo` to grant permissions `sadmin ALL=(ALL) NOPASSWD:ALL`
- add `dbus-run-session startplasma-wayland` to `~/.profile` for plasma autostart [link](https://phabricator.kde.org/D11478)
- for wifi, set Security to `WPA/WPA2 Personal`
- `xkbcommon: ERROR: couldn't find a Compose file for locale "C.UTF8" (mapped to "C.UTF8")`
  - cat /etc/locale.gen
  - add `en_US.UTF-8 UTF-8`
  - `sudo locale-gen`
  - `/etc/env.d/02locale`
  - add `LC_ALL="en_US.UTF-8"` and `LANG="en_US.UTF-8"`
  - `sudo env-update && source /etc/profile`

### Source

- https://www.linuxfordevices.com/tutorials/ubuntu/connect-wifi-terminal-command-line

#

# commands

| Description     | command                    |
| --------------- | -------------------------- |
| sync repo       | `emerge -sync`             |
| latest updates  | `emerge -pavuDU @world`    |
| package cleanup | `emerge --depclean`        |
| package search  | `emerge -p <package-name>` |
| eix update      | `sudo eix-update`          |
| USE Flags info  | `quse -Dve <flag>`         |
| package info    | `equery u <package name>`  |

#

# fwupd - linux firmware updates

  ```
  # 1. Install fwupd
  sudo emerge -pav sys-apps/fwupd

  # 2. Enable and start the service
  sudo systemctl enable --now fwupd.service

  # 3. Verify the daemon is running
  systemctl status fwupd.service

  # 4. Download the latest LVFS metadata
  sudo fwupdmgr refresh --force

  # 5. List all supported devices
  fwupdmgr get-devices

  # 6. Check for available firmware updates
  fwupdmgr get-updates

  # 7. Install all available updates
  sudo fwupdmgr update

  # 8. Reboot if prompted
  sudo reboot

  # 9. Verify firmware versions after reboot
  fwupdmgr get-devices

  # 10. View update history (optional)
  fwupdmgr get-history
 ```

# config files

<details>
<summary>portage config files and rules</summary>
- for masked packages

- `/etc/portage/package.accept_keywords`
- create `nano 99-global`

  ```
   app-editors/micro ~amd64
   app-shells/zoxide ~amd64
  ```
  
- `/etc/portage/make.conf`

  ```
  # These settings were set by the catalyst build script that automatically
  # built this stage.
  # Please consult /usr/share/portage/config/make.conf.example for a more
  # detailed example.

  ACCEPT_LICENSE="*"
  ACCEPT_KEYWORDS="~amd64"

  COMMON_FLAGS="-march=native -O2 -pipe"
  CFLAGS="${COMMON_FLAGS}"
  CXXFLAGS="${COMMON_FLAGS}"
  FCFLAGS="${COMMON_FLAGS}"
  FFLAGS="${COMMON_FLAGS}"

  # NOTE: This stage was built with the bindist USE flag enabled

  # This sets the language of build output to English.
  # Please keep this setting intact when reporting bugs.
  LANG=C.UTF-8

  LC_MESSAGES=en_US.UTF-8

  FEATURES="parallel-fetch"

  MAKEOPTS="-j16 -l17"

  GRUB_PLATFORMS="efi-64"

  VIDEO_CARDS="intel nvidia"

  USE="X wayland dist-kernel opengl vulkan vaapi udev alsa acl crypt ssl crypto_openssl -ipv6 -kde -gnome"

  GENTOO_MIRRORS="https://gentoo.osuosl.org/ \
  		  https://mirror.leaseweb.com/gentoo/ \
		  https://mirrors.mit.edu/gentoo-distfile/ "

  # emerge app-portage/cpuid2cpuflags
  # cpuid2cpuflags
  CPU_FLAGS_X86="aes avx avx2 avx512_bitalg avx512_vbmi2 avx512_vnni avx512_vp2intersect avx512_vpopcntdq avx512bw avx512cd avx512dq avx512f avx512ifma avx512vbmi avx512vl bmi1 bmi2 f16c fma3 mmx mmxext pclmul popcnt rdrand sha sse sse2 sse3 sse4_1 sse4_2 ssse3 vpclmulqdq"

  # INPUT_DEVICES="libinput"
  ```

- `/etc/X11/xorg.conf.d/90-touchpad.conf`
  ```
  Section "InputClass"
        Identifier "touchpad"
        MatchDevicePath "/dev/input/event*"
		MatchIsTouchpad "on"
        Driver "libinput"
        #Driver "synaptics"

        Option "Tapping" "true"
        Option "NaturalScrolling" "True"
        Option "TapButtonMap" "left middle right"

        Option "ThreeFingerSwipeLeft" "edge:left"
        Option "ThreeFingerSwipeRight" "edge:right"
        Option "AccelProfile" "adaptive"
        Option "AccelSpeed" "1"  # Adjust as needed (range is typically -1 to 1)
        Option "Speed" "1.0"       # Adjust this value for overall speed        
  EndSection

  ```

- gestures
  
  - `emerge -pav x11-misc/libinput-gestures`
  - `systemctl --user status libinput-gestures`
  - ` ~/.config/libinput-gestures.conf`

  ```
  #gesture swipe up 3  i3-msg focus output left
  #gesture swipe down 3 i3-msg focus output right
  gesture swipe left 3    i3-msg workspace next
  gesture swipe right 3  i3-msg workspace prev

  ```

- disable wallet

  - `/home/sadmin/.config/kwalletrc`
    ```
      [Wallet]
      Enabled=false
    ```

- polkit rule
  - `/etc/polkit-1/rules.d`
  
    ```
    polkit.addAdminRule(function(action, subject){
    return ["unix-group:wheel"];
    });
    ```
    
- package.use

  - `/etc/portage/package.use/package.use`
    `  # use flags. use one file
    
  ```
  sys-kernel/installkernel dracut grub systemd-boot
  sys-kernel/gentoo-kernel initramfs
  sys-boot/grub mount
  net-liba/gnutls tools
  sys-devel/gcc graphite
  sys-apps/systemd boot
  media-plugins/alsa-plugins pulseaudio
  media-video/wireplumber system-service
  media-video/pipewire v4l system-service sound-server pipewire-alsa extra ffmpeg libcamera bluetooth
  media-libs/freetype harfbuzz
  gui-libs/gtk4-layer-shell vala introspection
  gui-libs/gtk-layer-shell introspection
  gui-apps/waybar network tray wifi pipewire pulseaudio
  dev-libs/libdbusmenu gtk3
  gnome-extra/nm-applet appindicator
  net-wireless/blueman network pulseaudio
  media-fonts/nerdfonts meslo monospace firacode noto jetbrainsmono
  media-video/mpv pulseaudio pipewire sixel
  www-client/vivaldi proprietary-codecs widevine
  dev-libs/libxmlb introspection
  media-video/ffmpeg chromium opus -sdl
  x11-terms/kitty verify-sig wayland x
  media-libs/libshumate vala
  sys-apps/fwupd nvme synaptics uefi gnutls
  x11-libs/libdrm video_cards_amdgpu
  media-libs/libva glx
  media-gfx/flameshot imgur
  media-fonts/redhat otf variable
  sys-libs/zlib minizip
  x11-drivers/nvidia-drivers powerd persistenced
  app-misc/fastfetch ddcutil
  ```

- exclude from @world and not to remove when performing --depclean
  - `sudo emerge --deselect www-client/chromium`
  - `mkdir -p /etc/portage/sets`
  - `echo "www-client/chromium" >> /etc/portage/sets/manual-protected`
  - `echo "@manual-protected" >> /var/lib/portage/world_sets`

- `/etc/modprobe.d/nvidia.conf`

  ```
  # NVIDIA drivers options
  # See /usr/share/doc/nvidia-drivers-*/README.txt* for more information.

  # nvidia-drivers and nouveau / nova cannot be used at same time.
  # Comment out the following lines if you wish to allow either.
  blacklist nouveau
  blacklist nova_core

  # This is a new feature targeting wayland+HDR that not all wayland
  # compositors can handle properly yet, this disables it by default
  # for now. Feel free to re-enable if it works fine for you as it may
  # provide a performance gain when using HDR.
  # https://forums.developer.nvidia.com/t/365381
  # https://forums.developer.nvidia.com/t/371356
  options nvidia-drm color_pipeline=0

  # By default, NVIDIA will handle the console/tty display and allow
  # overriding DRM devices such as simpledrm. May or may not cause
  # issues like being unable to display/switch tty properly or resume
  # from sleep with *some* setups. Try disabling by uncommenting if
  # need to troubleshoot issues, and re-enable if unrelated.

  # after changing nvidia.conf, always run
  # sudo genkernel --install initramfs
  # sudo grub-mkconfig -o /boot/grub/grub.cfg
  
  options nvidia-drm fbdev=0

  # Suspend options. Notifiers=1 implies NVreg_PreserveVideoMemoryAllocations=1
  # which is needed to avoid issues when resuming from suspend esp. on wayland
  # (former systemd suspend services are not needed with kernel notifiers).
  options nvidia \
        NVreg_UseKernelSuspendNotifiers=1 \
	NVreg_TemporaryFilePath=/var/tmp

  # !!! Security Warning !!!
  # Do not change the DeviceFile options unless you know what you are doing.
  # Only add trusted users to the 'video' group, these users may be able to
  # crash, compromise, or irreparably damage the machine.
  options nvidia \
	NVreg_DeviceFileGID=27 \
	NVreg_DeviceFileMode=432 \
	NVreg_DeviceFileUID=0 \
	NVreg_ModifyDeviceFiles=1

  # Should be no need to touch anything below.
  alias char-major-195 nvidia
  alias /dev/nvidiactl char-major-195
  remove nvidia modprobe -r --ignore-remove nvidia-drm nvidia-modeset nvidia-uvm nvidia

  ```

</details>

#

# kernel upgrade

<details>
<summary>Kernel Upgrade (manual)</summary>
- `sudo emerge --sync`
- `emerge --ask --update --deep --with-bdeps=y --newuse sys-kernel/gentoo-sources`
- copy `current kernel` config file to the root(or any other) folder
  - `sudo cp /usr/src/linux/.config $(uname -r).config`
- Delete previous symlink and Set symlink to new kernel sources

  ```
  sudo rm /usr/src/linux
  sudo ln -sf /usr/src/linux-latest-gentoo /usr/src/linux
  ```
  
- Adjusting the .config file for the new kernel

  ```
  cd /usr/src/linux
  sudo cp ~/current-gentoo-x86_64.config .config
  ```
  
- mount boot partition `sudo mount /dev/sda1 /boot`
- compile kernel
  - using genkernel

  ```
    sudo genkernel all
  ```
  
  - Manually
    - cleanup new kernel configuration as older configuration will be used for new kernel compilation `sudo make mrproper`
    - use old config with by using `sudo make olddefconfig` You can use `sudo make menuconfig` for manual configuration or upgrading from much older kernel
    - `sudo make modules_prepare`
    - `sudo make -j5 && sudo make modules_install && sudo make install`
    - `sudo cp arch/x86_64/boot/bzImage /boot/kernel-new_kernel_version-gentoo`
    - `sudo genkernel --install initramfs`
- `sudo ls -l /boot`
- `sudo emerge @module-rebuild`
- `sudo grub-mkconfig -o /boot/grub/grub.cfg`
- `sudo umount /boot`
- `sudo reboot`

Make sure to reboot before cleaning any kernels.

- `sudo eclean-kernel -n 1`
</details>

#

# custom repository

- https://gpo.zugaina.org/
- guru khoverlay tatsh-overlay zGentoo
- `sudo eselect repository enable guru`
- `sudo emaint sync -r guru`
- `sudo emerge --ask dev-vcs/git app-eselect/eselect-repository`
- check `sudo ls /var/db/repos/guru/`

## fix repo sync issue

- `sudo eselect repository list -i`
- `sudo eselect repository remove 181` # repo number
- `sudo eselect repository enable 181` # can also use for fish. Example {$zGentoo}

## add custom repository (from git)

```
sudo eselect repository add <repo_name> git <url.git>
sudo emaint sync -r repo_name
```

# sound setup

- package.use
  ```
  media-video/wireplumber system-service
  media-video/pipewire pipewire-alsa v4l system-service extra elogind jack-client
  ```
- `sudo emerge -av sys-firmware/alsa-firmware sys-auth/rtkit media-video/wireplumber media-video/pipewire sys-firmware/sof-firmware`
- services
  ```
  sudo emerge -pav rtkit	
  systemctl --user enable --now pipewire.service pipewire-pulse.service wireplumber.service
  systemctl --user start pipewire.service pipewire-pulse.service wireplumber.service 
  systemctl status rtkit-daemo
  usermod -aG pipewire sadmin
  usermod -rG audio sadmin
  gpasswd -a $USER audio  
  ```
- Delete corrupt settings: If the settings of WirePlumber are corrupted it is possible to delete all user settings. [Stop](https://wiki.archlinux.org/title/Stop) the wireplumber.service [user unit](https://wiki.archlinux.org/title/User_unit), delete the settings with `rm -r ~/.local/state/wireplumber` Then, you can [start](https://wiki.archlinux.org/title/Start) the wireplumber.service [user unit](https://wiki.archlinux.org/title/User_unit) back. [source](https://wiki.archlinux.org/title/WirePlumber)

# sddm auto login

- `sudo nano /etc/sddm.conf` create if doesn't exist and add below

```
[Autologin]
User=linuxconfig
Session=plasma.desktop
```

# nfs share (qnap) local mount

- `cd /mnt`
- `sudo mkdir qmedia`
- `sudo mount -t nfs <nas-ip>:/storage/media /mnt/qmedia`
- add to `sudo micro /etc/fstab`
  ```
  <nas-ip>:/storage/media 	/mnt/qmedia		nfs		rw,_netdev	0	0
  ```

### source

- https://wiki.gentoo.org/wiki/Nfs-utils
- https://forums.gentoo.org/viewtopic-t-359620-start-0.html

# ebuild

<details>
<summary> ebuild Steps </summary>

- github trick for ebuild and example

```
EAPI=7
DESCRIPTION=""
HOMEPAGE=""

LICENSE=""
SLOT="0"
KEYWORDS="*"
IUSE=""

DEPEND=""
RDEPEND="${DEPEND}"

GITHUB_REPO=""
GITHUB_USER=""
GITHUB_TAG=""
SRC_URI="https://www.github.com/${GITHUB_USER}/${GITHUB_REPO}/tarball/${GITHUB_TAG} -> ${PN}--${GITHUB_TAG}.tar.gz"

DOCS=( AUTHORS README NEWS ChangeLog )

src_unpack() {
    unpack ${A}
    mv "${WORKDIR}/${GITHUB_USER}--${GITHUB_REPO}"-??????? "${S}" || die
}

src_prepare() {
    eautoreconf
    export CFLAGS="${CFLAGS} -fPIC"
    default
}

src_configure() {
    cd ${S}
    CFLAGS="${CFLAGS} -fPIC"
    ./configure --prefix=/usr || die
}

src_compile() {
    emake -j1 || die
}

src_install() {
    make DESTDIR="$D" install || die "install failed"
}

```

- `ebuild <buildfile-name>.ebuild digest`
- `ebuild <buildfile-name>.ebuild clean compile`
- `ebuild <buildfile-name>.ebuild clean install` install in temp dir
- `ebuild <buildfile-name>.ebuild clean merge`

## building tdf

- `sudo usermod -a -G portage sadmin`
- `sudo mkdir -p /var/db/repos/dashtoo/{metadata,profiles}`
- `sudo micro profiles/repo_name`
  - `dashtoo`
- `sudo micro metadata/layout.conf`
  ```
  masters = gentoo
  auto-sync = false
  ```
- `sudo micro /etc/portage/repos.conf/dashtoo.conf`
  ```
  [dashtoo]
  location = /var/db/repos/dashtoo
  ```
- `sudo mkdir -p app-misc/tdf`
- `sudo touch tdf-0.1.0.ebuild`

  ```
  EAPI=8
  DESCRIPTION="A terminal-based PDF viewer."
  HOMEPAGE="https://github.com/itsjunetime/tdf"
  SRC_URI="https://github.com/itsjunetime/tdf/archive/refs/tags/v0.1.0.tar.gz"

  LICENSE="MPL-2.0"
  SLOT="0"
  KEYWORDS="amd64 x86"
  IUSE=""

  DEPEND="x11-libs/cairo app-text/poppler dev-lang/rust-bin"
  RDEPEND="${DEPEND}"

  #DOCS=( LICENSE  README  CHANGELOG )

  ```

- OR can use auto
  - install `app-portage/pycargoebuild`
  - `git clone <repo>`
  - `cd <repo>` and `sudo pycargoebuild ./`

### source

- https://youtu.be/xUzjfyAZcq8
- https://wiki.gentoo.org/wiki/Writing_Rust_ebuilds

</details>

#

# cleanup

- sudo eclean-kernel -n 2
- eclean-dist -dp
- sudo emerge --depclean

# touchpad
- `sudo emerge -pav x11-misc/libinput-gestures dev-libs/libinput x11-drivers/xf86-input-libinput`

## sources
- https://github.com/KIRAN-KUMAR-K3/i3wm-touchpad.conf

# hyprland / waybar

## packages

```
sudo emerge -pav hyprshot hypridle swaync hyprpaper gentoolkit zstandard brighnessctl media-fonts/fontawesome net-wireless/bluez-tools blueman media-sound/pulseaudio-ctl media-sound/alsa-utils sys-firmware/alsa-firmware sys-auth/rtkit media-video/wireplumber media-video/pipewire sys-firmware/sof-firmware bluez-alsa xdg-desktop-portal-hyprland xdg-desktop-portal-gtk gui-apps/swww gui-apps/nwg-bar gui-apps/nwg-look qt6ct nwg-displays
```

## misc setups
- `nm-applet` enable `appindicator` use flag
- `blueman-applet` => `systemctl status bluetooth.service`
- vivaldi not appearing correctly => settings --> appearance --> `use native window`
- hyprland cursors => nwg-look --> set cursor --> update hyprland config file

## installing 9999 package

```
- /etc/portage/package.accept_keywords/package.accept_keywords
- =gui-apps/waybar-9999 **
- sudo emerge -pav =gui-apps/waybar-9999
```

## conf files

- `~/.config/xdg-desktop-portal/hyprland-portals.conf`

```
[preferred]
default=hyprland;gtk

```

## sources

- https://github.com/hyprwm/Hyprland/discussions/5867
- https://github.com/mylinuxforwork/dotfiles/tree/main/dotfiles/.config

# chroot / fix / file mounts

<details>
<summary>mount file system</summary>

```
# for nvme drives

# partitions: efi / swap / root / boot [to be fixed with new installation: boot to be the second one]

mount /dev/nvme0n1p3 /mnt/gentoo
swapon /dev/nvme0n1p2
mount /dev/nvme0n1p4 /mnt/gentoo/boot

mkdir -p /mnt/gentoo/boot/efi
mount /dev/nvme0n1p1 /mnt/gentoo/boot/efi

# for sda drives

mount /dev/sda3 /mnt/gentoo
swapon /dev/sda2
mount /dev/sda1 /mnt/gentoo/boot

cd /mnt/gentoo
lsblk
```

```
mount --types proc /proc /mnt/gentoo/proc
```

```
mount --rbind /sys /mnt/gentoo/sys
mount --make-rslave /mnt/gentoo/sys
```

```
mount --rbind /dev /mnt/gentoo/dev
mount --make-rslave /mnt/gentoo/dev
```

```
mount --bind /run /mnt/gentoo/run
mount --make-slave /mnt/gentoo/run
```

```
test -L /dev/shm && rm /dev/shm && mkdir /dev/shm
mount --types tmpfs --options nosuid,nodev,noexec shm /dev/shm
```

```
chroot /mnt/gentoo /bin/bash
source /etc/profile
export PS1="(chroot) ${PS1}"
```

before reboot

```
exit
cd
umount -l /mnt/gentoo/dev{/shm,/pts,}
umount -R /mnt/gentoo
```

</details>

# new setup

<details>
<summary>setup</summary>

- liveimage boot
- connect wifi
- `sudo su`
- `passwd`
- `lsblk`
- `fdisk /dev/nvme0n1`
- ```
  # partitions

  partition 1 => EFI (1G) => mkfs.vfat -F 32 /dev/nvme0n1p1
  partition 2 => boot (2G) => mkfs.ext4 /dev/nvme0n1p2
  partition 3 => swap (12G) => mkswap/swapon /dev/nvme0n1p3
  partition 4 => / (remainig) => mkfs.ext4 /dev/nvme0n1p4
  ```

- ```
  # mount partitions

  mount /dev/nvme0n1p4 /mnt/gentoo
  mount /dev/nvme0n1p2 /mnt/gentoo/boot
  mkdir -p /mnt/gentoo/boot/efi
  mount /dev/nvme0n1p1 /mnt/gentoo/boot/efi
  swapon /dev/nvme0n1p3
  ```

- `lsblk`
- go through the installation
- `systemctl status sddm.service`
</details>
