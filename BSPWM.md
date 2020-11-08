<!-- TOC -->

- [Goal](#goal)
- [Install Arch](#install-arch)
  - [Keymap](#keymap)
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
  - [Graphic driver](#graphic-driver)
- [BSPWM](#bspwm)
  - [Customize](#customize)

<!-- /TOC -->

## Goal

- Install BSPWM on Arch Linux

## Install Arch

### Keymap

- Set keymaps:

```sh
loadkeys jp106
```

### Mirrorlist

- Optimize mirror list:

```sh
pacman -Syyy
pacman -S reflector
reflector -c Japan --sort rate --save /etc/pacman.d/mirrorlist
```

### Disk Partitioning

- Disk partitioning with fdisk (Linux File System only):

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

- Install base packages:

```sh
pacstrap /mnt base linux linux-firmware vim
```

### fstab

- Generate fstab file:

```sh
genfstab -U /mnt >> /mnt/etc/fstab
```

### chroot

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
- # en_US.UTF-8 UTF-8
+ en_US.UTF-8 UTF-8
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
reflector git bluez bluez-utils pulseaudio-bluetooth ntfs-3g
```

### Grub install

- Grub install and make config:

```sh
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

### Systemd (Network Manager and Bluetooth)

- Activate services:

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

- Give priviledge:

```sh
EDITOR=vim visudo
```

```udiff
- # %wheel all=(all) all
+ %wheel all=(all) all
```

### Exit chroot

- Reboot:

```sh
exit
umount -a
reboot
```

### Graphic driver

- Graphic card:

```sh
sudo pacman -S nvidia nvidia-utils nvidia-dkms
```

## BSPWM

- Display server, window manager and etc.:

```sh
sudo pacman -S xorg xorg-xinit bspwm picom dmenu sxhkd nitrogen alacritty firefox arandr
```

- Create config files:

```sh
mkdir .config/bspwm
mkdir .config/sxhkd
cp /usr/share/doc/bspwm/examples/bspwmrc .config/bspwm/
cp /usr/share/doc/bspwm/examples/sxhkdrc .config/sxhkd/
```

- Change terminal emulator:

```sh
vim /.config/sxhkd/sxhkdrc
```

```udiff
super + Return
-     urxvt
+     alacritty
```

- xinitrc:

```sh
cp /etc/X11/xinit/xinitrc .xinitrc
vim .xinitrc
```

```udiff
- twm &
- xclock -geometry 50x50-1+1 &
- xterm -geometry 80x50+494+51 &
- xterm -geometry 80x20+494+0 &
- exec xterm -geometry 80x66+0+0 -name login
+ setxkbmap jp &
+ picom -f &
+ exec bspwm
```

- picom:

```sh
sudo vim /etc/xdg/picom.conf
```

```udiff
- vsync = true;
+ #vsync = true;
```

- Start window manager:

```sh
startx
```

### Customize

- Change resolution:

```sh
arandr  # choose resolution and save as a shell script
chmod +x .screenlayout/dislay.sh
vim .xinitrc
```

```udiff
setkbmap ch &
+ $HOME/.screenlayout/display.sh
picom -f &
```

- Restart window manager after leave bspwm (super + alt + q):

```sh
startx
```

- Cursor:

```sh
vim .xinitrc
```

```udiff
setkbmap ch &
$HOME/.screenlayout/display.sh
+ xsetroot -cursor_name left_ptr
picom -f &
```

- Nitrogen
  - Preferences > Add > Pictures > OK > Apply

```sh
vim .xinitrc
```

```udiff
setkbmap ch &
$HOME/.screenlayout/display.sh
nitrogen --restore &
xsetroot -cursor_name left_ptr
picom -f &
```
