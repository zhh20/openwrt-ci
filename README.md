# IPQ60XX-RE-SS-01-NOWIFI

京东云 RE-SS-01 的 OpenWrt 云编译：无 WIFI + 有线 NSS + 25.12 内核。

[![Build](https://github.com/zhh20/openwrt-ci/actions/workflows/IPQ60XX-RE-SS-01-NOWIFI.yml/badge.svg)](https://github.com/zhh20/openwrt-ci/actions/workflows/IPQ60XX-RE-SS-01-NOWIFI.yml)
[![Release](https://img.shields.io/badge/下载-Releases-blueviolet.svg)](https://github.com/zhh20/openwrt-ci/releases/tag/IPQ60XX-RE-SS-01-NOWIFI)

| 项目 | 值 |
| :--- | :--- |
| 设备 | 京东云 RE-SS-01（`qualcommax/ipq60xx`，无 WIFI） |
| 源码 | [LibWrt](https://github.com/LiBwrt/LibWrt.git) 分支 `25.12-nss` |
| 内核 | 25.12.x |
| 包管理 | apk |
| 地址 / 账号 | `10.0.0.1`，`root` / `password` |
| 环境 / 耗时 | GitHub Actions `ubuntu-24.04`，约 3.5 小时 |

## 怎么编译

`Actions` → `IPQ60XX-RE-SS-01-NOWIFI` → `Run workflow`。每月 1 日 08:00（北京时间）也会自动跑一次。

编译完成后固件发布到 [`Releases`](https://github.com/zhh20/openwrt-ci/releases/tag/IPQ60XX-RE-SS-01-NOWIFI)，每次构建覆盖更新同一个 Tag：

- `*-sysupgrade.bin` —— 升级用
- `*-factory.bin` —— 首次刷入用
- `sha256sums` / `*.manifest` / `build.config` 等附带文件

## 文件

```
.github/workflows/IPQ60XX-RE-SS-01-NOWIFI.yml   编译流程
configs/RE-SS-01.config                        编译配置（增删插件改这里）
ress01.sh                                      自定义脚本（默认 IP、附加插件）
```

## 两个坑

1. **`runs-on` 不要写 `ubuntu-latest`**：初始化脚本按发行版代号白名单校验，`ubuntu-latest` 已指向 26.04，会直接报 `Unsupported OS` 退出。固定 `ubuntu-24.04`。
2. **apk 不会自动替换同虚拟包**：如 `ip-full` 与 `ip-tiny` 同时选中，会在最后 `package/install` 报 `unable to select packages`。`luci-app-passwall` 依赖 `ip-full`，所以配置里只留 `ip-full`。

## 说明

个人自用固件。工作流模板来自 [breeze303/openwrt-ci](https://github.com/breeze303/openwrt-ci) 与 [haiibo/OpenWrt](https://github.com/haiibo/OpenWrt)（MIT），固件源码为 LibWrt。刷机有风险，使用后果自负，禁止商用。
