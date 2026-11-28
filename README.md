# dysk for TerraMaster TOS

在终端运行 dysk，查看挂载文件系统的可用空间，并按需选择输出列。上游开发者为 Denys Séguret，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-dysk/releases)

```sh
dysk --all --csv --cols mp+type+free --filter "(remote=false & free>0B) | type=xfs"
```

生成 CSV 时可选择输出列，并用组合条件筛选匹配的挂载点。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包提供上游许可。 [官方 Release](https://github.com/Canop/dysk/releases/tag/v3.8.2) · [对应版本源码](https://github.com/Canop/dysk/tree/v3.8.2) · [源码归档](https://github.com/Canop/dysk/archive/refs/tags/v3.8.2.tar.gz)
