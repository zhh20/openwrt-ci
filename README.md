# IPQ60XX-RE-SS-01-NOWIFI

京东云 RE-SS-01（IPQ60XX / IPQ6018）的 OpenWrt 云编译仓库：**无 WIFI + 有线 NSS 加速 + 6.12 内核**，单机型、单工作流、每月自动构建一次。

[![Build](https://github.com/zhh20/openwrt-ci/actions/workflows/IPQ60XX-RE-SS-01-NOWIFI.yml/badge.svg)](https://github.com/zhh20/openwrt-ci/actions/workflows/IPQ60XX-RE-SS-01-NOWIFI.yml)
[![Release](https://img.shields.io/badge/下载-Releases-blueviolet.svg)](https://github.com/zhh20/openwrt-ci/releases/tag/IPQ60XX-RE-SS-01-NOWIFI)

## 固件信息

| 项目 | 值 |
| :--- | :--- |
| 设备 | 京东云 RE-SS-01（`qualcommax` / `ipq60xx`，profile `jdcloud_re-ss-01`） |
| 无线 | 无（`NOWIFI`，已关闭 `DRIVER_11AC/11AX`、`hostapd`、`wpad`、`ath11k`） |
| NSS | 有线 NSS 加速（`NSS_DRV_*`、`kmod-qca-nss-drv-*`） |
| 源码 | [LiBwrt](https://github.com/LiBwrt/LibWrt.git) 分支 `25.12-nss` |
| 内核 | 6.12.x（最近一次构建：`6.12.121`） |
| 包管理 | apk（`CONFIG_USE_APK=y`） |
| 默认地址 | `10.0.0.1` |
| 默认账号 | `root` / `password` |
| 构建环境 | GitHub Actions，`ubuntu-24.04`，约 3.5 小时 |
| 发布 Tag | `IPQ60XX-RE-SS-01-NOWIFI`（每次构建覆盖更新，不新增 release） |

已内置的主要插件：PassWall（含 Xray/SingBox/Haproxy/SS-Rust）、HomeProxy、Sing-Box、SmartDNS、ChinaDNS-NG、Lucky、qBittorrent-EE、Samba4、ZeroTier、WireGuard、QoS、Watchcat、WOL+、TTYD、Argon 主题、iperf3、htop、btrfs-progs。

## 目录结构

```
.
├── .github/workflows/
│   └── IPQ60XX-RE-SS-01-NOWIFI.yml   # 唯一的编译工作流
├── configs/
│   └── RE-SS-01.config            # 编译配置（增量式，只写与默认不同的项）
├── ress01.sh                      # DIY 脚本：改默认 IP、TTYD 免登录、追加插件
├── README.md
└── LICENSE                        # MIT（源自 P3TERX 模板）
```

除此之外没有别的文件——其余机型、X86、IPQ807X 的工作流与配置都已移除。

## 触发编译

两种方式：

1. **手动**：仓库 `Actions` → 左侧 `IPQ60XX-RE-SS-01-NOWIFI` → `Run workflow` → 选 `main` 分支执行。
2. **定时**：每月 1 日 00:00 UTC（北京时间 08:00）自动跑一次。

编译完成后固件自动发布到 [`Releases`](https://github.com/zhh20/openwrt-ci/releases/tag/IPQ60XX-RE-SS-01-NOWIFI)，包含：

- `libwrt-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-sysupgrade.bin` —— 已在跑 OpenWrt 时升级用
- `libwrt-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-factory.bin` —— 首次刷入用
- `sha256sums`、`profiles.json`、`*.manifest`、`build.config`、`config.buildinfo`、`Packages.tar.gz`

构建失败时 release 不会更新，页面上的文件仍是上一次成功构建的产物。

## 定制

- **加减插件**：直接编辑 `configs/RE-SS-01.config`，按 `CONFIG_PACKAGE_<包名>=y` 追加，注释形式 `# CONFIG_PACKAGE_<包名> is not set` 表示显式排除。这个文件是"增量配置"，其余包由 `make defconfig` 按 target 默认值补齐。
- **改默认设置**：编辑 `ress01.sh`（改默认 IP、TTYD 免登录、`git clone` 追加第三方插件都在这里）。
- **换源码/分支/发布 Tag**：改工作流顶部的 `env`（`REPO_URL`、`REPO_BRANCH`、`FIRMWARE_TAG`、`FIRMWARE_RELEASE`）。

## 两个必须记住的坑

1. **`runs-on` 只能写具体版本，不要用 `ubuntu-latest`。**
   immortalwrt 的 `init_build_environment.sh` 按 `/etc/os-release` 的 `VERSION_CODENAME` 做白名单校验，`ubuntu-latest` 现已指向 Ubuntu 26.04，代号不在白名单里，会在初始化阶段直接报 `[ERROR] Unsupported OS, use Ubuntu 20.04 instead.` 退出。当前固定 `ubuntu-24.04`（代号 `noble`，脚本支持）。

2. **apk 不会自动替换同虚拟包的多 provider，互斥包只能留一个。**
   例如 `ip-full` 与 `ip-tiny` 都 `provides: ip`，同时选中会编译到最后一步 `package/install` 才报 `ERROR: unable to select packages ... conflicts`。`luci-app-passwall` 硬依赖 `ip-full`，所以配置里必须 `CONFIG_PACKAGE_ip-full=y` + `# CONFIG_PACKAGE_ip-tiny is not set`。同类需要留意的还有 `dnsmasq` / `dnsmasq-full`、`ca-certificates` / `ca-bundle`、`wpad-*` 系列。

## 本地复现

Ubuntu 22.04 / 24.04 上：

```bash
# 1. 依赖
curl -fsSL https://build-scripts.immortalwrt.org/init_build_environment.sh -o /tmp/init.sh
sudo bash /tmp/init.sh

# 2. 源码
git clone --depth 1 -b 25.12-nss https://github.com/LiBwrt/LibWrt.git openwrt
cd openwrt

# 3. 套配置
cp ../configs/RE-SS-01.config .config
make defconfig
./scripts/feeds update -a && ./scripts/feeds install -a

# 4. 跑 DIY 脚本（注意要在 openwrt 目录下执行）
bash ../ress01.sh

# 5. 下载 + 编译
make download -j8
make -j$(nproc)
```

## 致谢与免责

- 工作流模板与构建脚本来源：[breeze303/openwrt-ci](https://github.com/breeze303/openwrt-ci)、[haiibo/OpenWrt](https://github.com/haiibo/OpenWrt)，底层为 [P3TERX](https://p3terx.com) 的 Actions 模板（MIT License）。
- 固件源码： [LiBwrt](https://github.com/LiBwrt/LibWrt.git)、[immortalwrt](https://github.com/immortalwrt/immortalwrt)。
- 本仓库仅为个人自用固件的编译记录，不对任何人使用本固件造成的直接或间接损失负责，禁止用于任何商业用途。刷机有变砖风险，请自行评估并遵守当地法律法规。
