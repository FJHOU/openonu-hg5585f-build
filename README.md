# openonu-hg5585f-build

基于上游 [OpenONU/OpenONU](https://github.com/OpenONU/OpenONU)（Linux 7.4，Airoha AN7581）的**单机型云编译仓库**：只编烽火 **HG5585F 联通版（CU）**，仓库里只有 1 个 workflow + 1 个 config，每次运行现 clone 上游源码编译并发布 Release，不需要 Fork 上游。

## 仓库结构

| 路径 | 作用 |
| --- | --- |
| `configs/hg5585f.config` | 唯一配置：`CONFIG_TARGET_airoha=y` / `CONFIG_TARGET_airoha_an7581=y` / 只选 `fiberhome_hg5585f-cu`、`fiberhome_hg5585f-cu-usb-sfp` 两个变体 |
| `.github/workflows/build-hg5585f.yml` | 释放磁盘 → clone 上游 → 恢复 ccache → feeds update/patch/install → 生成 .config 并硬校验"启用机型=2 且必须是 cu 两个变体" → 下载 → 编译 → 只收 HG5585F 的 .itb → 发 Release |

## 怎么跑

1. 打开 **Actions → Build OpenONU HG5585F → Run workflow**，`ccache` 保持勾选（首次冷编，之后靠 ccache 提速）。
2. 编完去 **Releases**，一次会拿到 4 个固件：
   - `*hg5585f-cu*sysupgrade.itb` / `*hg5585f-cu*recovery.itb`
   - `*hg5585f-cu-usb-sfp*sysupgrade.itb` / `*hg5585f-cu-usb-sfp*recovery.itb`
   - 同目录还有 `sha256sums.txt`

push 到 `master` 也会自动触发（只改 README 不触发）。

## 两个 CU 变体怎么选

两者共用同一份 `an7581-fiberhome-hg5585f-cu-common.dtsi`，区别只在 `variant = "usb-sfp"`：

| 变体 | 适用机器 |
| --- | --- |
| `fiberhome_hg5585f-cu` | 标准联通版：2.5G 电口 + 3×千兆 |
| `fiberhome_hg5585f-cu-usb-sfp` | 板上多出 **10G SFP+ 笼子**和 **USB3 口**的联通版，会多出 `lan5`（10gbase-r）/`lan6`（2.5g 走 usb_pcs）两个 netdev |

判断方法：看设备背面/主板有没有 SFP 插槽和 USB-A 口。有 → 用 `usb-sfp` 那版；没有 → 用标准版。

> 注意：两个变体的 `SUPPORTED_DEVICES` 互相包含，sysupgrade 不会拦你刷错，刷错了网络仍能用，但 SFP/USB 相关节点会与实际硬件不符。确认清楚再刷。

## 和上游 build-firmware.yml 的差别

| 项 | 上游 build-firmware.yml | 本仓库 |
| --- | --- | --- |
| 机型 | AN7581 14 个 + AN7583 3 个一起编 | 只编 HG5585F 的 2 个 CU 变体 |
| 耗时 | 数小时（两轮 fleet） | 单机型，通常 1～1.5 小时 |
| 配置 | 现场拼 `.config` + `configs/common.config` | 直接 `cp configs/hg5585f.config` |
| 产物 | 全部 17 机型的 itb/bin | 只留 HG5585F 的 itb + manifest |
| 校验 | 17 个产物断言 | 断言"启用机型数=2"且必须是 cu / cu-usb-sfp |
| 代理/存储 | 带 dae + honk + tailscale + samba4 + 存储挂载 | 全部去掉，精简 |

## 配置里装了什么

- **PON/NPU 原生栈**：`luci-app-pon`、`airoha-pon-debug`、`luci-app-airoha-npu`（含 `/dev/mem` + busybox devmem，读 FE/PLL 状态）
- **DNS**：`dnsmasq-full`（前端 53）+ `smartdns`（后端，可挂 CN/EN 分组、DoT/DoH）
- **IPTV 无盒方案**：`omcproxy` + `msd_lite` + `luci-app-iptv`
- **转发**：FullCone、`kmod-nf-conntrack-bridge`、nft flowtable 硬件 offload、BBR、CAKE
- **维护工具**：`kmod-mtd-rw`、`ubi-utils`/`nand-utils`/`mtd-utils`、`i2c-tools`、`mdio-tools`、`ip-full`、`ethtool`、`iperf3`、`tcpdump-mini`、`zram-swap`
- **主题/中文**：`luci-theme-openonu`、`luci-ssl`、zh_Hans
- Wi-Fi（MT7916D）由设备包 `DEVICE_PACKAGES` 带入（`kmod-mt7915e`/`kmod-mt7916-firmware`/`wpad-openssl`），不在 config 里重复写

按需去掉的：dae/honk/tailscale/WireGuard/v2ray-geoip/geosite、samba4/wsdd2/hd-idle、block-mount 与 fs 驱动（`kmod-fs-ext4`/`ntfs3`/`exfat`）。

## 刷机注意

- 产物是 **UBI FIT `.itb`**，不是 `.bin`；走原厂/已解锁的 U-Boot 的 web 恢复页或 sysupgrade 都能用。
- 首次进 OpenONU 建议先刷 `recovery.itb`（initramfs，不落盘）验证网口和光口，再刷 `sysupgrade.itb` 落盘。
- 刷之前备份原厂分区：`factory`（含 PON/无线校准）、`bosa`/`ri` 等；HG5585F 的分区卷名要和上游 `an7581-fiberhome-ubi-parts.dtsi` 对得上。
- 光口异常时先看 `ubus call luci.pon status`（或 `/sys/kernel/debug/airoha-xpon-pon/frontend`）的 TX/RX/LOS，再决定是否重刷。
