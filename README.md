# ZWRT F7615UV3b 云编译复原包

目的：按已刷入固件的 `buildinfo`，在 GitHub Actions 上重新走一遍云编译。
默认输入复原原构建：上游提交 `15f21c4a1342346522f4a75b22f34eea509386d6`、
固定 feeds 提交、五机型 multi-profile 配置。也可以选 `f7615-only` 只编本机。

## 文件

- `.github/workflows/build-zwrt-f7615uv3b.yml`：云编译工作流，手动触发。
- `config/exact-multi.diffconfig`：原固件 `config.buildinfo` 原样副本（五机型）。
- `config/f7615-only.diffconfig`：去掉 multi-profile 与其他机型后的单机配置。
- `config/feeds.conf.pinned`：原固件 `feeds.buildinfo` 原样副本（feeds 固定提交）。

## 使用方法

1. 在 GitHub 新建一个空仓库（私有或公开均可）。
2. 把本目录全部文件上传到仓库根目录，注意 `.github` 是隐藏目录，不要漏。
3. 打开仓库的 Actions 页，左侧选 `Build ZWRT F7615UV3b (pinned reproduction)`。
4. 点 `Run workflow`，保持默认输入（`exact-multi`）直接运行；或改选 `f7615-only`。
5. 编译完成后，在该次运行页面底部下载 artifact，里面有 initramfs、
   sysupgrade、buildinfo、生效配置和 SHA256SUMS。

## 本地先行校验（可选，在本目录执行）

```bash
python3 -c "import yaml; yaml.safe_load(open('.github/workflows/build-zwrt-f7615uv3b.yml')); print('yaml ok')"
```
作用：检查工作流 YAML 语法是否合法，输出 `yaml ok` 表示通过。

```bash
grep -E '^CONFIG_TARGET' config/exact-multi.diffconfig
```
作用：查看原构建选了哪些机型，应包含五台设备且含 `zte_f7615uv3b`。

```bash
cat config/feeds.conf.pinned
```
作用：查看四个 feeds 的固定提交号，云编译会按这些提交拉取软件源。

## 注意事项

- 重编固件的 SHA-256 一般与已刷入包不同（构建时间、主机名、路径都会进镜像），
  这是正常的。核对标准是 BOARD、设备树、分区、软件包清单一致，不是哈希相等。
- `exact-multi` 的 rootfs 会包含其他机型的驱动包（如 ZX279201、FTTR、mesh），
  这正是已刷入固件的实际构成；`f7615-only` 更干净，但与已刷入包不再等同。
- 编译产物刷入前必须再核对：sysupgrade 的 CONTROL 为 `BOARD=zte_f7615uv3b`、
  kernel 小于 16 MiB、设备树 compatible 含 `zte,f7615uv3b`。工作流已自动检查前两项。
- 本包不含任何账号、密码或密钥；云编译在你自己的 GitHub 仓库里运行。

## Optimized profile (default)

- Single device only (zte_f7615uv3b); the other 4 boards' drivers/apps from
  the multi-profile union are not built in.
- ttyd web terminal and UPnP (miniupnpd + LuCI apps) removed, including
  their exclusive libraries (libuv, libwebsockets-full, libcap-ng).
- Built from pinned upstream directly, so the third-party builder's preset
  APK repository/signing key are not included.
- Kept: LuCI, flowproxy, fwupdate, Wake-on-LAN, zte-iptv, and diagnostic
  tools (iperf3, tcpdump, htop, curl, nano, rsync, arping).
