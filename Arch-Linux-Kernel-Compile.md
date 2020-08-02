## Log
```
mori@arch ~ % cd kernelbuild
mori@arch kernelbuild %
mori@arch kernelbuild % asp update linux
mori@arch kernelbuild % asp export linux
mori@arch kernelbuild % cd linux
mori@arch linux % vim PKGBUILD
```

```udiff
- pkgbase=linux
+ pkgbase=linux-custom
```

```
mori@arch linux % makepkg -os
=> ERROR occured (about gpg key)
mori@arch linux % gpg --keyserver key.openpgp.org --recv-keys 3B94A80E50A77C7
mori@arch linux % makepkg -os
mori@arch linux % tree -C -L 2
.
├── archlinux-linux
│   ├── branches
│   ├── config
│   ├── description
│   ├── FETCH_HEAD
│   ├── HEAD
│   ├── hooks
│   ├── info
│   ├── objects
│   ├── packed-refs
│   └── refs
├── config
├── PKGBUILD
├── sphinx-workaround.patch
└── src
    ├── archlinux-linux <- Kernel source code here
    ├── config -> /home/mori/kernelbuild/linux/config
    └── sphinx-workaround.patch -> /home/mori/kernelbuild/linux/sphinx-workaround.patch
```

- After editing source code, compile and install custom kernel:

```
mori@arch linux % cd ..
mori@arch kernelbuild % asp update
mori@arch kernelbuild % cd linux
mori@arch linux % makepkg -s
mori@arch linux % sudo pacman -U linux-custom-[version].arch1-1-x86_64.pkg.tar.zst linux-custom-headers-[version].arch1-1-x86_64.pkg.tar.zst
mori@arch linux % su
root@arch linux # grub-mkconfig > /boot/grub/grub.cfg
```

> - keyservers
>   - [https://keys.openpgp.org](https://keys.openpgp.org)
>   - [https://keys.mailvelope.com](https://keys.mailvelope.com)
>   - [http://pgp.mit.edu](http://pgp.mit.edu) <- this is not work for me

> [Kernel/Arch Build System](https://wiki.archlinux.org/index.php/Kernel/Arch_Build_System)
> 