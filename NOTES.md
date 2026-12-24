chenOS 1.0 (linux) — 可启动镜像
================================

- 内核：Debian 官方 `6.12.117+deb13-amd64` bzImage
- initramfs：chenOS 自建（`/init` 为字符内核，含静态 busybox 1.37.0），1.04 MB
- 引导：ISO9660 + El Torito（isolinux，BIOS，no-emulation）
- 完整镜像：`chenOS-1.0-linux.iso`，13,449,216 字节
- sha256：`291e8c12263e02029e805baff66f98833ebca10ae2eb7e388f9177d9a3f8a0a6`

分 8 份（每份 1,681,152 字节）
--------------------------------
合并：

    cat chenOS-1.0-linux.iso.part? > chenOS-1.0-linux.iso
    sha256sum chenOS-1.0-linux.iso

Windows（PowerShell / cmd）：

    cmd /c copy /b chenOS-1.0-linux.iso.part0+chenOS-1.0-linux.iso.part1+chenOS-1.0-linux.iso.part2+chenOS-1.0-linux.iso.part3+chenOS-1.0-linux.iso.part4+chenOS-1.0-linux.iso.part5+chenOS-1.0-linux.iso.part6+chenOS-1.0-linux.iso.part7 chenOS-1.0-linux.iso
    Get-FileHash chenOS-1.0-linux.iso -Algorithm SHA256

启动
----
- 虚拟机：`qemu-system-x86_64 -cdrom chenOS-1.0-linux.iso -m 512`
- 真机：刻盘，或用 Ventoy 把 ISO 放进 U 盘
- 不要 `dd` 到 U 盘：本镜像未做 hybrid MBR
- 纯 UEFI、无 CSM 的机器引导不了

开机后
------
先看到 CHENOS 字符字（`_ - | / \` 五种笔画栅格化），接 busybox shell：
`neofetch` / `logo` / `ls` / `cat` / `mount` / `dmesg` / `poweroff`。

未验证项
--------
引导过程没有在真机或虚拟机实跑（构建环境无 qemu/KVM）。已验证：ISO 结构（PVD、El Torito 引导目录校验和为 0、isolinux boot info table 三字段回填）、`/init` 逻辑在宿主机用同一份 busybox 跑通。
