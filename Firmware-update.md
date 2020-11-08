<!-- TOC -->

- [System](#system)
- [fwupdmgr](#fwupdmgr)
- [In case, updates don't apply](#in-case-updates-dont-apply)

<!-- /TOC -->

## System

- OS: Ubuntu 18.04 (64bit)
- Device: Thinkpad X1 Carbon (6th)

## fwupdmgr

- Install

```sh
sudo apt install fwupd
```

- Check device for updates

```sh
fwupdmgr get-updates
```

- Update

```sh
fwupdmgr update
```

## In case, updates don't apply

- Download .cab file
- Install

```sh
fwupdmgr install [path-to-.cab]
```
