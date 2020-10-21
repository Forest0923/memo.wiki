<!---
/data/app/*
/storage/emulated/0/Download
--->

## System

- Linux v5.8

## Tools

- apktool
  - `yay -S android-apktool`
- dex2jar
  - `yay -S dex2jar`
- jd-cmd
  - `yay -S jd-cmd`
  - <https://github.com/kwart/jd-cli>

## Commands

- Decompress:

```
user@host ~ $ apktool d -s -o decompiled base.apk
```

- Convert `.dex` files to `.jar`:

```
user@host decompiled $ dex2jar classes.dex
user@host decompiled $ dex2jar classes2.dex
...
```

- Decompile:

```
user@host decompiled $ jd-cmd classes-dex2jar.jar -od src
user@host decompiled $ jd-cmd classes2-dex2jar.jar -od src
...
```

or

```
user@host decompiled $ java -jar jd-cli.jar classes-dex2jar.jar -od src
user@host decompiled $ java -jar jd-cli.jar classes2-dex2jar.jar -od src
...
```