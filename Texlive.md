## System

- OS: Arch

## Install commands

- Install texlive and language package:

```
sudo pacman -S texlive-most texlive-langjapanese
```

- Add jlisting.sty:

```
sudo mkdir -p /usr/local/share/texmf/tex/latex/jlisting
sudo mv jlisting.sty /usr/local/share/texmf/tex/latex/jlisting/
cd /usr/local/share/texmf/tex/latex/
sudo mktexlsr
```
