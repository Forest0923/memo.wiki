<!-- TOC -->

- [Package manager](#package-manager)
- [Shell](#shell)
- [Terminal](#terminal)
- [Editor](#editor)
- [Backup](#backup)
- [Browser](#browser)
- [Virtual Machine Monitor](#virtual-machine-monitor)
- [Password manager](#password-manager)
- [Anti virus](#anti-virus)
- [Firewall](#firewall)
- [Messaging apps](#messaging-apps)
- [Office](#office)
- [rclone-browser](#rclone-browser)
- [Display theme, icon theme](#display-theme-icon-theme)
- [Fonts](#fonts)

<!-- /TOC -->

## Package manager

- Yay

```sh
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

- Paru

```sh
git clone https://aur.archlinux.org/paru
cd paru
makepkg -si
```

## Shell

- zsh

```sh
sudo pacman -S zsh zsh-completions
chsh -s $(which zsh) # or chsh -s /bin/zsh
```

## Terminal

- Alacritty

```sh
sudo pacman -S alacritty
```

- Xfce4 terminal

```sh
sudo pacman -S xfce4-terminal
```

- Gnome terminal

```sh
yay -S gnome-terminal-transparency
```

- tmux

```sh
sudo pacman -S tmux
```

- Power line

```sh
sudo pacman -S powerline powerline-fonts
```

## Editor

- VSCode

```sh
yay -S visual-studio-code-bin
```

## Backup

- Timeshift

```sh
yay -S timeshift
```

## Browser

- Brave browser (nightly)

```sh
yay -S brave-nightly-bin
```

## Virtual Machine Monitor

- KVM

```sh
sudo pacman -S virt-manager qemu qemu-arch-extra ovmf vde2 \
               ebtables dnsmasq bridge-utils openbsd-netcat
sudo systemctl enable libvirtd.service
sudo systemctl start libvirtd.service
sudo vim br10.xml
```

```udiff
+ <network>
+   <name>br10</name>
+   <forward mode='nat'>
+     <nat>
+       <port start='1024' end='65535'/>
+     </nat>
+   </forward>
+   <bridge name='br10' stp='on' delay='0'/>
+   <ip address='192.168.30.1' netmask='255.255.255.0'>
+     <dhcp>
+       <range start='192.168.30.50' end='192.168.30.200'/>
+     </dhcp>
+   </ip>
+ </network>
```

```sh
sudo virsh net-define br10.xml
sudo virsh net-start br10
sudo virsh net-autostart br10
```

- VirtualBox

```sh
sudo pacman -S virtualbox virtualbox-host-modules-arch
reboot
```

## Password manager

- Bitwarden

```sh
yay -S bitwarden-bin
```

## Anti virus

- clamav

```sh
sudo pacman -S clamav clamtk
sudo freshclam
sudo systemctl start clamav-freshclam.service
sudo systemctl enable clamav-freshclam.service
sudo systemctl start clamav-daemon.service
sudo systemctl enable clamav-daemon.service
```

## Firewall

```sh
sudo pacman -S gufw
sudo systemctl start ufw
sudo systemctl enable ufw
sudo ufw enable
```

## Messaging apps

- Discord

```sh
yay -S discord
```

- Slack

```sh
yay -S slack-desktop
```

## Office

- LibreOffice

```sh
sudo pacman -S libreoffice
```

## rclone-browser

## Display theme, icon theme

```sh
yay -S matcha-gtk-theme
sudo pacman -S papirus-icon-theme breeze
```

## Fonts

- Japanese:

```sh
sudo pacman -S otf-ipaexfont
yay -S ttf-ms-fonts
yay -S ttf-windows
```

- Chinese & Hangul:

```sh
sudo pacman -S adobe-source-han-sans-cn-fonts // Chinese
sudo pacman -S adobe-source-han-sans-tw-fonts // Chinese
sudo pacman -S adobe-source-han-sans-kr-fonts // hangul
```