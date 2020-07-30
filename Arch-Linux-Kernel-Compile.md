## Log
```bash
mori@arch ~ % cd build
mori@arch build %
mori@arch build % asp update linux
remote: Enumerating objects: 1439, done.
remote: Counting objects: 100% (1439/1439), done.
remote: Compressing objects: 100% (427/427), done.
remote: Total 8619 (delta 1280), reused 1018 (delta 1012), pack-reused 7180
Receiving objects: 100% (8619/8619), 1.94 MiB | 1.19 MiB/s, done.
Resolving deltas: 100% (3575/3575), done.
From https://github.com/archlinux/svntogit-packages
 * branch            packages/linux -> FETCH_HEAD
 * [new branch]      packages/linux -> packages/packages/linux
mori@arch build % asp export linux
==> exporting linux:trunk
mori@arch build % ls
linux
mori@arch linux % vim PKGBUILD
```

```udiff
- pkgbase=linux
+ pkgbase=linux-custom
```

```bash

```

> [Kernel/Arch Build System](https://wiki.archlinux.org/index.php/Kernel/Arch_Build_System)
> 
> [Arch Linux – Compile your own kernel](https://turlucode.com/arch-linux-compile-your-own-kernel/)
>
> [ArchLinux 2016.06.01: カーネルを再ビルドする](https://www.hiroom2.com/2016/06/05/archlinux-%E3%82%AB%E3%83%BC%E3%83%8D%E3%83%AB%E3%82%92%E5%86%8D%E3%83%93%E3%83%AB%E3%83%89%E3%81%99%E3%82%8B/)
>
> [Kernel Compilation in Arch Linux](https://cs4118.github.io/dev-guides/arch-kernel-compilation.html)