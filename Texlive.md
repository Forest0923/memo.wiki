<!-- TOC -->

- [System](#system)
- [Install commands](#install-commands)

<!-- /TOC -->

## System

- OS: Arch

## Install commands

- Install texlive and language package:

```sh
sudo pacman -S texlive-full texlive-langjapanese
```

- Add jlisting.sty:

```sh
sudo mkdir -p /usr/local/share/texmf/tex/latex/jlisting
sudo mv jlisting.sty /usr/local/share/texmf/tex/latex/jlisting/
cd /usr/local/share/texmf/tex/latex/
sudo mktexlsr
```
