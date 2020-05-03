## Systems
- Ubuntu 18.04 LTS (minimal install)

## Initial settings

### Update and upgrade
At first, upgrade apt with following commands.

```
sudo apt update
sudo apt upgrade
```

### Change language of home directory
- English name is easier to operate on the command line than Japanese name.

```
env LANGUAGE=C LC_MESSAGES=C xdg-user-dirs-gtk-update
```

### Blank screen after an hour

```
gsettings set org.gnome.desktop.session idle-delay 3600
```

- Select `Update names`.

### Change apt server

```
sudo sed -i.bak -e 's%http://jp.archive.ubuntu.com/ubuntu/%http://ftp.yz.yamagata-u.ac.jp/pub/linux/ubuntu/archives/%g' /etc/apt/sources.list
```

### Make shutdown time short

```
sudo sed -i 's/#DefaultTimeoutStopSec=90s/#DefaultTimeoutStopSec=90s\nDefaultTimeoutStopSec=10s/' /etc/systemd/system.conf
```

> [systemd](https://www.freedesktop.org/software/systemd/man/systemd.service.html)

### Change resolution

```
xrandr --output Virtual1 --mode 1440x900
```

### Firewall
### Mute sounds at terminal

## Applications and softwares
- vim

```
sudo apt install vim-gtk3
```

- emacs
- vscode
- git
- tmux
- gcc
- build essential
- tweaks
- LibreOffice

