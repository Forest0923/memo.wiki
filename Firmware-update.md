## System
- OS: Ubuntu 18.04 (64bit)
- Device: Thinkpad X1 Carbon (6th)

## fwupdmgr
- Install

```
sudo apt install fwupd
```

- Check device for updates

```
fwupdmgr get-updates
```

- Update

```
fwupdmgr update
```

## In case, updates don't apply
- Download .cab file
- Install

```
fwupdmgr install [path-to-.cab]
```

