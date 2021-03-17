<!-- TOC -->

- [System](#system)
- [Commands](#commands)
  - [Keymap](#keymap)
  - [Time](#time)
  - [Mirrorlist](#mirrorlist)
  - [Disk Partitioning](#disk-partitioning)
  - [Base Install](#base-install)
  - [fstab](#fstab)
  - [chroot](#chroot)
  - [Localization](#localization)
  - [Set hostname and hosts](#set-hostname-and-hosts)
  - [Root password](#root-password)
  - [Install grub and etc](#install-grub-and-etc)
  - [Grub install](#grub-install)
  - [Systemd (Network Manager and Bluetooth)](#systemd-network-manager-and-bluetooth)
  - [Add user](#add-user)
  - [Exit chroot](#exit-chroot)
  - [Check network:](#check-network)
  - [Graphic driver](#graphic-driver)
  - [Desktop environment](#desktop-environment)
  - [Basic Apps](#basic-apps)
- [Reference](#reference)

<!-- /TOC -->

## System

- CPU: Intel
- UEFI Boot

## Commands

### Keymap

- Change keymap:

```sh
loadkeys jp106
```

### Time

- Timedatectl:

```sh
timedatectl set-ntp true
```

### Mirrorlist

- Optimize mirror list:

```sh
pacman -Syy
pacman -S reflector
reflector -c Japan --sort rate --save /etc/pacman.d/mirrorlist
```

### Disk Partitioning

- Disk partitioning:

```sh
gdisk /dev/vda
```

- Format partitions:

```sh
mkfs.fat -F32 /dev/vda1
mkfs.btrfs /dev/vda2
```

- Mount partitions (create subvolume):

```sh
mount /dev/vda2 /mnt
btrfs su cr /mnt/@
umount /mnt
mount -o compress=lzo,subvol=@ /dev/vda2 /mnt
mkdir -p /mnt/boot/efi
mount /dev/vda1 /mnt/boot/efi
```

### Base Install

- Install base package:

```sh
pacstrap /mnt base linux linux-firmware vim
```

### fstab

- Generate fstab file:

```sh
genfstab -U /mnt >> /mnt/etc/fstab
```

### chroot

- chroot:

```sh
arch-chroot /mnt
```

### Localization

- Hardware clock:

```sh
ln -sf /usr/share/zoneinfo/Asia/Tokyo /etc/localtime
hwclock --systohc
```

- locale:

```sh
vim /etc/locale.gen
```

```udiff
- # en_US.UTF-8
+ en_US.UTF-8
```

```sh
locale-gen
echo LANG=en_US.UTF-8 >> /etc/locale.conf
echo KEYMAP=jp106 >> /etc/vconsole.conf
```

### Set hostname and hosts

- Hostname:

```sh
vim /etc/hostname
```

```udiff
+ arch
```

- Hosts:

```sh
vim /etc/hosts
```

```udiff
+ 127.0.0.1   localhost
+ ::1         localhost
+ 127.0.1.1   arch.localdomain    arch
```

### Root password

- Set root password:

```sh
passwd
```

### Install grub and etc

- Install bootloader, network tools, and etc:

```sh
pacman -S grub efibootmgr networkmanager network-manager-applet wireless_tools \
wpa_supplicant dialog os-prober mtools dosfstools base-devel linux-headers \
reflector cron git bluez bluez-utils xdg-utils xdg-user-dirs
```

### Grub install

- Grub install and make config:

```sh
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

### Systemd (Network Manager and Bluetooth)

- Activate network:

```sh
systemctl enable NetworkManager
systemctl enable bluetooth
```

### Add user

- Add user:

```sh
useradd -mG wheel mori
passwd mori
```

- Give the user priviledge:

```sh
EDITOR=vim visudo
```

```udiff
- # %wheel all=(all) all
+ %wheel all=(all) all
```

### Exit chroot

- Reboot

```sh
exit
umount -a
reboot
```


### Check network:

```sh
ip a
```

### Graphic driver

- Graphic card:

```sh
# Intel
sudo pacman -S xf86-video-intel
# nvidia
sudo pacman -S nvidia nvidia-utils nvidia-dkms
```

### Desktop environment

- Display server:

```sh
sudo pacman -S xorg
```

- Display manager:

```sh
# lightdm
sudo pacman -S lightdm lightdm-gtk-greeter
# gdm
sudo pacman -S gdm
```

- Desktop environment:

```sh
# xfce
sudo pacman -S xfce4 xfce4-goodies
# gnome
sudo pacman -S gnome gnome-tweaks
# budgie
sudo pacman -S budgie-desktop gnome
```

- Activate display manager:

```sh
# lightdm
systemctl enable lightdm
# gdm
systemctl enable gdm
```

### Basic Apps

- Timeshift:

```sh
yay -S timeshift
```

- Audio:

```sh
sudo pacman -S pulseaudio
```

- Browser:

```sh
sudo pacman -S firefox
```

- Mozc:

```sh
sudo pacman -S fcitx-mozc fcitx-im fcitx-configtool
```

- Reboot:

```sh
reboot
```

## Reference

> [How to install Arch Linux with BTRFS on UEFI - YouTube](https://www.youtube.com/watch?v=aAAUU3t55YQ)
