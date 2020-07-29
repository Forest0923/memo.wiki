## Package manager

- Yay

```
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

## Shell

- zsh

```
sudo pacman -S zsh zsh-completions
chsh -s $(which zsh)
```

## Terminal

- Alacritty

```
sudo pacman -S alacritty
```

- Xfce4 terminal

```
sudo pacman -S xfce4-terminal
```

- Gnome terminal

```
yay -S gnome-terminal-transparency
```

- tmux

```
sudo pacman -S tmux
```

- Power line

```
sudo pacman -S powerline powerline-fonts
```

## Editor

- VSCode

```
yay -S visual-studio-code-bin
```

## Backup

- Timeshift

```
yay -S timeshift
```

## Browser

- Brave browser (nightly)

```
yay -S brave-nightly-bin
```

## Virtual Machine Monitor

- KVM

```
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

```
sudo virsh net-define br10.xml
sudo virsh net-start br10
sudo virsh net-autostart br10
```

- VirtualBox

```
sudo pacman -S virtualbox virtualbox-host-modules-arch
reboot
```

## Password manager

- Bitwarden

```
yay -S bitwarden-bin
```

## Anti virus

- clamav

```
sudo pacman -S clamav clamtk
sudo freshclam
sudo systemctl start clamav-freshclam.service
sudo systemctl enable clamav-freshclam.service
sudo systemctl start clamav-daemon.service
sudo systemctl enable clamav-daemon.service
```

## Firewall

```
sudo pacman -S gufw
sudo systemctl start ufw
sudo systemctl enable ufw
sudo ufw enable
```

## Messaging apps

- Discord

```
yay -S discord
```

- Slack

```
yay -S slack-desktop
```

## Office

- LibreOffice

```
sudo pacman -S libreoffice
```

## rclone-browser

## Display theme, icon theme

```
yay -S matcha-gtk-theme
sudo pacman -S papirus-icon-theme breeze
```

## Fonts

```
sudo pacman -S otf-ipaexfont
yay -S ttf-ms-fonts
yay -S ttf-windows
```
