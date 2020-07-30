## Applications
### vim

```
sudo apt install vim-gtk3
```

### emacs
- Add ppa:

```
sudo add-apt-repository ppa:kelleyk/emacs
sudo apt update
sudo apt upgrade
```

- If only need CUI:

```
sudo apt install emacs26-nox
```

- GUI:

```
sudo apt install emacs26
```

### vscode

```
sudo snap install code --classic
```

### git

```
sudo apt install git
```

### tmux

```
sudo apt install tmux
```

### build essential

```
sudo apt install build-essential
```

### tweaks

```
sudo apt install gnome-tweak-tool
```

### LibreOffice

```
sudo add-apt-repository ppa:libreoffice/ppa
sudo apt update
sudo apt upgrade
sudo apt install libreoffice
```

### Google Chrome

```
echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" | sudo tee /etc/apt/sources.list.d/google-chrome.list
wget -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
sudo apt update
sudo apt install google-chrome-stable
```

### Firewall

```
sudo apt install gufw
sudo ufw enable
sudo ufw default DENY
```

