# chenOS 1.0 (linux)

13.4 MB 的可启动镜像：Debian 官方 6.12.117 内核 + chenOS 自建的 initramfs（`/init` 就是字符内核）。开机先画 CHENOS 字符字，再进 busybox shell。

## 下载

到 [Releases](../../releases/latest) 拿：

- `chenOS-1.0-linux.iso` —— 完整镜像，直接丢进虚拟机或 Ventoy
- `chenOS-1.0-linux.iso.part0` … `.part7` —— 同样的东西拆成 8 份，每份 1,681,152 字节

合并：

```bash
cat chenOS-1.0-linux.iso.part? > chenOS-1.0-linux.iso
sha256sum chenOS-1.0-linux.iso
# 291e8c12263e02029e805baff66f98833ebca10ae2eb7e388f9177d9a3f8a0a6
```

## 怎么用

```bash
qemu-system-x86_64 -cdrom chenOS-1.0-linux.iso -m 512
```

真机就刻盘或 Ventoy。**不要** `dd` 到 U 盘（没做 hybrid MBR）；纯 UEFI 无 CSM 的机器启不了。

开机后用 `neofetch`、`logo`、`ls`、`cat`、`mount`、`dmesg`、`poweroff`。

## 这个仓库自己会构建

`Releases` 里的产物由 [`.github/workflows/release.yml`](.github/workflows/release.yml) 生成：它从 chenos.netlify.app 拉 4 个分片 → 拼回 → 校验 sha256 → 拆成 8 份 → 发 Release。二进制不靠人手传。

更多细节见 [NOTES.md](NOTES.md)，主页在 <https://chenos.netlify.app>。
