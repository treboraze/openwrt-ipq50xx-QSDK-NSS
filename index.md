# 固件与软件包

这棵树每次构建产出两样东西：固件镜像，以及**这次构建自己的软件包仓库**。
kmod 依赖 `kernel=<版本>~<vermagic>`，只能装在同一个构建的镜像上，
所以每个构建的包放在自己的目录里，不覆盖别的构建。

本次构建 **`build-20270102_004156`**

| | |
|---|---|
| OpenWrt | `v25.12.7` (`9b2171e9c4`) |
| 本仓库 | `7429d2c` |
| 构建时间 | 2027-01-01 20:22 UTC |
| 软件包 | 128 个 |
| 镜像 | 17 个文件，5 个机型 |

## 软件包源

镜像里已经把这次构建的源写在第一行，`apk update` 之后就能装本构建的 kmod：

```sh
apk update
apk add kmod-fs-ext4        # 举例，任何本构建编出来的包都可以
```

其它构建的镜像要换成自己那个目录：

```
https://treboraze.github.io/openwrt-ipq50xx-QSDK-NSS/build-20270102_004156/packages.adb
```

索引：[`packages.adb`](build-20270102_004156/packages.adb)（APK v3，本构建 128 个包）。

**只 `apk add`，不要 `apk upgrade`**。源里有 `kernel-*`，整体升级等于换内核，
而这棵树的内核是打过补丁的，换上去的包没人测过。

## 固件

### 升级（已经跑 OpenWrt）

| 机型 | 文件 | 大小 | sha256 | 下载 |
|---|---|---|---|---|
| CMCC PZ-L8 | `openwrt-qualcommax-ipq50xx-cmcc_pz-l8-squashfs-sysupgrade.bin` | 16.6 MB | `660402e2f5f902cc…` | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-cmcc_pz-l8-squashfs-sysupgrade.bin) |
| H3C Magic NX30 | `openwrt-qualcommax-ipq50xx-h3c_magic-nx30-squashfs-sysupgrade.bin` | 16.6 MB | `a9b6591ce178d790…` | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-h3c_magic-nx30-squashfs-sysupgrade.bin) |
| H3C Magic RC3000 HW-B | `openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v1-HW-B-squashfs-sysupgrade.bin` | 16.6 MB | `7ebee593a26b9e00…` | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v1-HW-B-squashfs-sysupgrade.bin) |
| H3C Magic RC3000 HW-A | `openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v2-HW-A-squashfs-sysupgrade.bin` | 16.6 MB | `336b35f6aa888362…` | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v2-HW-A-squashfs-sysupgrade.bin) |
| H3C Magic RC3000 HW-C | `openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v3-HW-C-squashfs-sysupgrade.bin` | 16.6 MB | `780cc8950b8e798a…` | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v3-HW-C-squashfs-sysupgrade.bin) |

### 从厂商固件写入

| 机型 | 文件 | 大小 | sha256 | 下载 |
|---|---|---|---|---|
| CMCC PZ-L8 | `openwrt-qualcommax-ipq50xx-cmcc_pz-l8-squashfs-factory.ubi` | 17.5 MB | `dd3fdcdf7cbc2507…` | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-cmcc_pz-l8-squashfs-factory.ubi) |
| H3C Magic NX30 | `openwrt-qualcommax-ipq50xx-h3c_magic-nx30-squashfs-factory.ubi` | 17.5 MB | `be04caeb084fcff1…` | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-h3c_magic-nx30-squashfs-factory.ubi) |
| H3C Magic RC3000 HW-B | `openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v1-HW-B-squashfs-factory.ubi` | 17.5 MB | `bd5373cd6e7cd748…` | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v1-HW-B-squashfs-factory.ubi) |
| H3C Magic RC3000 HW-A | `openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v2-HW-A-squashfs-factory.ubi` | 17.5 MB | `7fa715e3077742c2…` | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v2-HW-A-squashfs-factory.ubi) |
| H3C Magic RC3000 HW-C | `openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v3-HW-C-squashfs-factory.ubi` | 17.5 MB | `3d1ff3225ba44f95…` | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v3-HW-C-squashfs-factory.ubi) |

### U-Boot 网页恢复（同时改分区表）

| 机型 | 文件 | 大小 | sha256 | 下载 |
|---|---|---|---|---|
| CMCC PZ-L8 | `openwrt-qualcommax-ipq50xx-cmcc_pz-l8-uboot-recovery-116m.fit` | 18.0 MB | `c08fe062b7586c59…` | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-cmcc_pz-l8-uboot-recovery-116m.fit) |

### U-Boot 网页恢复

| 机型 | 文件 | 大小 | sha256 | 下载 |
|---|---|---|---|---|
| CMCC PZ-L8 | `openwrt-qualcommax-ipq50xx-cmcc_pz-l8-uboot-recovery.fit` | 17.5 MB | `f261f469eeebbaa2…` | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-cmcc_pz-l8-uboot-recovery.fit) |

### 内存启动

| 机型 | 文件 | 大小 | sha256 | 下载 |
|---|---|---|---|---|
| CMCC PZ-L8 | `openwrt-qualcommax-ipq50xx-cmcc_pz-l8-initramfs-uImage.itb` | 16.6 MB | `39fefa7d9b077f85…` | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-cmcc_pz-l8-initramfs-uImage.itb) |
| H3C Magic NX30 | `openwrt-qualcommax-ipq50xx-h3c_magic-nx30-initramfs-uImage.itb` | 16.6 MB | — | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-h3c_magic-nx30-initramfs-uImage.itb) |
| H3C Magic RC3000 HW-B | `openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v1-HW-B-initramfs-uImage.itb` | 16.6 MB | — | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v1-HW-B-initramfs-uImage.itb) |
| H3C Magic RC3000 HW-A | `openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v2-HW-A-initramfs-uImage.itb` | 16.6 MB | — | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v2-HW-A-initramfs-uImage.itb) |
| H3C Magic RC3000 HW-C | `openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v3-HW-C-initramfs-uImage.itb` | 16.6 MB | — | [下载](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/openwrt-qualcommax-ipq50xx-h3c_magic-rc3000v3-HW-C-initramfs-uImage.itb) |

完整的校验和：[`sha256sums`](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/download/build-20270102_004156/sha256sums)。

## 其它构建

只保留最近 4 个构建；更早的目录已删除，用那些构建的镜像装包需要重新刷机。

- `build-20270102_004156` — [包索引](build-20270102_004156/packages.adb) · [Release](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/tag/build-20270102_004156)
- `build-20270101_201509` — [包索引](build-20270101_201509/packages.adb) · [Release](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/tag/build-20270101_201509)
- `build-20270101_153828` — [包索引](build-20270101_153828/packages.adb) · [Release](https://github.com/treboraze/openwrt-ipq50xx-QSDK-NSS/releases/tag/build-20270101_153828)

## 文档

- [完整说明](manual.html) · [English](README.en.html)
- [刷机与恢复](docs/RECOVERY.html) · [H3C 机型](docs/H3C.html) · [WIFILI 数据面](docs/WIFILI.html)
