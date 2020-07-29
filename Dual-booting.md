## System

- Preinstalled OS: Windows 10 (64 bit Home)
- CPU: Intel
- GPU: Nvidia
- SSD
    - win
    - linux

## Goal

- Dual booting Windows 10 and Arch Linux
- Arch Linux with BTRFS
- Install BSPWM on Arch

## Commands

- Set keymaps:

```
loadkeys jp106
```

- Optimize mirror list:

```
pacman -Syyy
pacman -S reflector
reflector -c Japan --sort rate --save /etc/pacman.d/mirrorlist
```

- Find windows EFI partition:

```
fdisk -l
```

- In my case:
    - sda: HDD 1TB
    - sdb: SSD 256GB (Windows)
        - sdb1: EFI
        - sdb2: Microsoft reserved
        - sdb3: C drive
        - sdb4: recovery
    - sdc: SSD 512GB (for Linux)
    - sdd: Boot USB

- Disk partitioning:

```
fdisk /dev/sdc
```

```
g
n
(Enter)
(Enter)
(Enter)
w
```

- Formatting:

```
mkfs.btrfs /dev/sdb1
```

- Mount partitions:

```
mount /dev/sdb1 /mnt
btrfs su cr /mnt/@
umount /mnt
mount -o compress=lzo,subvol=@ /dev/sdb1 /mnt
mkdir -p /mnt/boot/efi
mount /dev/sda2 /mnt/boot/efi

mkdir /mnt/windows_c
mount /dev/sda4 /mnt/windows_c

mkdir /mnt/windows_d
mount /dev/sdc1 /mnt/windows_d
```

- Install base packages:

```
pacstrap /mnt base linux linux-firmware vim intel-ucode
```

- Generate fstab file:

```
genfstab -U /mnt >> /mnt/etc/fstab
```

- chroot

```
arch-chroot /mnt
```

- Localization:

```
ln -sf /usr/share/zoneinfo/Asia/Tokyo /etc/localtime
hwclock --systohc
vim /etc/locale.gen
```

```udiff
- # en_US.UTF-8 UTF-8
+ en_US.UTF-8 UTF-8
```

```
locale-gen
echo LANG=en_US.UTF-8 >> /etc/locale.conf
echo KEYMAP=jp106 >> /etc/vconsole.conf
```

- Set hostname and hosts:

```
vim /etc/hostname
```

```udiff
+ arch
```

```
vim /etc/hosts
```

```udiff
+ 127.0.0.1   localhost
+ ::1         localhost
+ 127.0.1.1   arch.localdomain    arch
```

- Set root password:

```
passwd
```

- Install bootloader, network tools, and etc:

```
pacman -S grub efibootmgr networkmanager network-manager-applet wireless_tools \
wpa_supplicant dialog os-prober mtools dosfstools base-devel linux-headers \
reflector git bluez bluez-utils pulseaudio-bluetooth ntfs-3g
```

- Grub install and make config:

```
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

- Activate services:

```
systemctl enable NetworkManager
systemctl enable bluetooth
```

- Add user:

```
useradd -mG wheel mori
passwd mori
```

- Give priviledge:

```
EDITOR=vim visudo
```

```udiff
- # %wheel all=(all) all
+ %wheel all=(all) all
```

- Reboot:

```
exit
umount -a
reboot
```

- Graphic card:

```
sudo pacman -S nvidia nvidia-utils
```

- Copy fonts from windows:

```
sudo mkdir /usr/share/fonts/WindowsFonts
sudo cp /windows/Windows/Fonts/* /usr/share/fonts/WindowsFonts/
sudo chmod 644 /usr/share/fonts/WindowsFonts/*
fc-cache -f
```

- Display server, window manager and etc.:

```
sudo pacman -S xorg xorg-xinit bspwm picom dmenu sxhkd nitrogen alacritty firefox arandr
```

- Create config files:

```
mkdir .config/bspwm
mkdir .config/sxhkd
cp /usr/share/doc/bspwm/examples/bspwmrc .config/bspwm/
cp /usr/share/doc/bspwm/examples/sxhkdrc .config/sxhkd/
```

- Change terminal emulator:

```
vim /.config/sxhkd/sxhkdrc
```

```udiff
super + Return
-     urxvt
+     alacritty
```

- xinitrc:

```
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

```
sudo vim /etc/xdg/picom.conf
```

```udiff
- vsync = true;
+ #vsync = true;
```

- Start window manager:

```
startx
```

## Customize

- Change resolution:

```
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

```
startx
```

- Cursor:

```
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

```
vim .xinitrc
```

```udiff
setkbmap ch &
$HOME/.screenlayout/display.sh
nitrogen --restore &
xsetroot -cursor_name left_ptr
picom -f &
```

