## System
- CPU: Intel
- GPU: Intel
- UEFI Boot

## Commands
- Change keymap:

```
loadkeys jp106
```

- Timedatectl:

```
timedatectl set-ntp true
```

- Optimize mirror list:

```
pacman -Syy
pacman -S reflector
reflector -c Japan --sort rate --save /etc/pacman.d/mirrorlist
```

- Disk partitioning:

```
gdisk /dev/sda
```

- Format partitions:

```
mkfs.fat -F32 /dev/sda1
mkfs.btrfs /dev/sda2
```

- Mount partitions (create subvolume):

```
mount /dev/sda2 /mnt
btrfs su cr /mnt/@
umount /mnt
mount -o compress=lzo,subvol=@ /dev/sda2 /mnt
mkdir -p /mnt/boot/efi
mount /dev/sda1 /mnt/boot/efi
```

- Install base package:

```
pacstrap /mnt base linux linux-firmware vim
```

- Generate fstab file:

```
genfstab -U /mnt >> /mnt/etc/fstab
```

- chroot:

```
arch-chroot /mnt
```

- Localization:

```
timedatectl list-timezones | grep Tokyo
ln -sf /usr/share/zoneinfo/Asia/Tokyo /etc/localtime
hwclock --systohc
vim /etc/locale.gen     # uncomment en_US.UTF-8
locale-gen
echo LANG=en_US.UTF-8 >> /etc/locale.conf
echo KEYMAP=jp106 >> /etc/vconsole.conf
```

- Set hostname and hosts:

```
vim /etc/hostname       # e.g.) arch
vim /etc/hosts
BOF
127.0.0.1   localhost
::1         localhost
127.0.1.1   arch.localdomain    arch
EOF
```

- Set root password:

```
passwd
```

- Install bootloader, network tools, and etc:

```
pacman -S grub efibootmgr networkmanager network-manager-applet wireless_tools wpa_supplicant dialog os-prober mtools dosfstools base-devel linux-headers reflector cron git xdg-utils xdg-user-dirs
```

- Grub install and make config:

```
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

- Activate network:

```
systemctl enable NetworkManager
```

- Add user:

```
useradd -mG wheel mori
passwd mori
```

- Give the user priviledge:

```
EDITOR=vim visudo       # uncomment %wheel all=(all) all
```

- Reboot

```
exit
umount -a
reboot
```

- Check network:

```
ip a
```

- Graphic card:

```
# Intel
sudo pacman -S xf86-video-intel
# nvidia
sudo pacman -S nvidia nvidia-utils
```

- Display server:

```
sudo pacman -S xorg
```

- Display manager:

```
# lightdm
sudo pacman -S lightdm lightdm-gtk-greeter
# gdm
sudo pacman -S gdm
```

- Desktop environment:

```
# xfce
sudo pacman -S xfce4 xfce4-goodies
# gnome
sudo pacman -S gnome gnome-tweaks
# budgie
sudo pacman -S budgie-desktop gnome 
```

- Audio:

```
sudo pacman -S pulseaudio
```

- Browser:

```
sudo pacman -S firefox
```

- Mozc:

```
sudo pacman -S fcitx-mozc fcitx-im fcitx-configtool
```

- Activate display manager:

```
# lightdm
systemctl enable lightdm
# gdm
systemctl enable gdm
```

- Reboot:

```
reboot
```

## Applications

- Yay

```
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

- Timeshift

```
# yay
yay -S timeshift
# git
git clone https://aur.archlinux.org/timeshift.git
cd timeshift
makepkg -si PKGBUILD
```

- VSCode

```
yay -S visual-studio-code-bin
```

- Discord

```
yay -S discord
```

- Brave browser (nightly)

```
yay -S brave-nightly-bin
```

- LibreOffice

```
sudo pacman -S libreoffice
```

## Appearance

- Display theme, icon theme:

```
yay -S matcha-gtk-theme
sudo pacman -S papirus-icon-theme breeze
```

- Fonts:

```
sudo pacman -S otf-ipaexfont
yay -S ttf-ms-fonts
```

- Wallpaper

```
sudo pacman -S archlinux-wallpaper
```


## Reference

> [How to install Arch Linux with BTRFS on UEFI - YouTube](https://www.youtube.com/watch?v=aAAUU3t55YQ)
