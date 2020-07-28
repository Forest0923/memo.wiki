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

## Message app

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

## Display theme, icon theme

```
yay -S matcha-gtk-theme
sudo pacman -S papirus-icon-theme breeze
```

## Fonts

```
sudo pacman -S otf-ipaexfont
yay -S ttf-ms-fonts
```
