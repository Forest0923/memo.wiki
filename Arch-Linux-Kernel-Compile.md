## Log
```
mori@arch ~ % cd build
mori@arch build %
mori@arch build % asp update linux
mori@arch build % asp export linux
mori@arch build % cd linux
mori@arch linux % vim PKGBUILD
```

```udiff
- pkgbase=linux
+ pkgbase=linux-custom
```

```
mori@arch linux % makepkg -os

```

> [openpgp](https://keys.openpgp.org)
>
> [Kernel/Arch Build System](https://wiki.archlinux.org/index.php/Kernel/Arch_Build_System)
> 