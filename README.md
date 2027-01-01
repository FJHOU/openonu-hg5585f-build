# openonu-hg5585f-build

基于上游 [OpenONU/OpenONU](https://github.com/OpenONU/OpenONU)（Linux 7.4，Airoha AN7581）的**单机型云编译仓库**：只编烽火 **HG5585F 的 CU（联通版）与 CT（电信版）两个变体**，仓库里只有 1 个 workflow + 1 个 config，每次运行现 clone 上游源码编译并发布 Release，不需要 Fork 上游。

## 仓库结构

| 路径 | 作用 |
| --- | --- |
| `configs/hg5585f.config` | 唯一配置：`CONFIG_TARGET_airoha=y` / `CONFIG_TARGET_airoha_an7581=y` / 只选 `fiberhome_hg5585f-cu`、`fiberhome_hg5585f-ct` |
| `.github/workflows/build-hg5585f.yml` | 释放磁盘 → clone 上游 → 恢复 ccache → feeds update/patch/install → clone Maofan 主题到 `package/maofan` → 生成 .config 并硬校验"启用机型=2 且必须是 cu / ct" → 下载 → 编译 → 只收 HG5585F 的 .itb → 发 Release |

## 怎么跑

1. 打开 **Actions → Build OpenONU HG5585F → Run workflow**，`ccache` 保持勾选（首次冷编，之后靠 ccache 提速）。
2. 编完去 **Releases**，一次会拿到 4 个固件：
   - `*hg5585f-cu*sysupgrade.itb` / `*hg5585f-cu*recovery.itb`
   - `*hg5585f-ct*sysupgrade.itb` / `*hg5585f-ct*recovery.itb`
   - 同目录还有 `sha256sums.txt`

push 到 `master` 也会自动触发（只改 README 不触发）。

## CT 和 CU 怎么选

两个变体是**两套硬件**，不是同一台机器的可选版本：

| 变体 | 硬件与网络映射 |
| --- | --- |
| `fiberhome_hg5585f-cu` | 联通版。四个面板口直接映射到交换芯片内部 `GSW PHY1–4`（`lan1`–`lan4`） |
| `fiberhome_hg5585f-ct` | 电信版。2.5G 口走**外置 MaxLinear GPY211C PHY**（`gdm4` → `lan1`，`2500base-x`，复位脚 GPIO34，显式写了 PHY ID 67c9.de10 以免热启动探测到复位中的 PHY），设备包额外带 `kmod-phy-maxlinear` |

判断方法：看原厂固件里 2.5G 口是「外置 2.5G PHY 芯片」还是「交换芯片自带口」；也可以直接看主板丝印/PHY 芯片有没有 MaxLinear 字样。不确定就先刷 `recovery.itb` 试跑。

> 中转提示：`fiberhome_hg5585f-cu` 的 `SUPPORTED_DEVICES` 里包含 `fiberhome,hg5585f-cu-usb-sfp`，`-ct` 同理包含 `fiberhome,hg5585f-ct-usb-sfp`。所以带 10G SFP+ / USB3 的 usb-sfp 硬件用这两份固件 sysupgrade **不会被拦**，但 SFP/USB 相关节点不会出现在设备树里，那部分口用不了。

## 和上游 build-firmware.yml 的差别

| 项 | 上游 build-firmware.yml | 本仓库 |
| --- | --- | --- |
| 机型 | AN7581 14 个 + AN7583 3 个一起编 | 只编 HG5585F 的 cu / ct |
| 耗时 | 数小时（两轮 fleet） | 两个变体，通常 1～1.5 小时 |
| 配置 | 现场拼 `.config` + `configs/common.config` | 直接 `cp configs/hg5585f.config` |
| 产物 | 全部 17 机型的 itb/bin | 只留 HG5585F 的 itb + manifest |
| 校验 | 17 个产物断言 | 断言"启用机型数=2"且必须是 cu / ct |
| 主题 | `luci-theme-openonu` | `luci-theme-maofan` + 仪表盘三件套（源码现 clone） |
| USB 打印 | 无 | `kmod-usb-printer`（依赖经 sed 修补）+ `p910nd` |
| 产物收集 | `-name '*.itb'` | 同上游写法（不按机型名过滤：`DEVICE_VENDOR/DEVICE_MODEL` 拼出来的文件名大小写不固定） |
| 代理/存储 | 带 dae + honk + tailscale + samba4 + 存储挂载 | 全部去掉，精简 |

## 主题：Maofan（毛帆）

上游 feeds 里没有这个主题，所以 workflow 在 feeds 装完之后直接 clone 你的目标仓库并把 `packages/` 下的包拷进源码树 `package/maofan/`：

```bash
git clone --depth 1 https://github.com/huladabang/luci-theme-maofan.git /tmp/maofan
cp -r /tmp/maofan/packages/{luci-theme-maofan,luci-app-maofan,maofan-data,maofan-stun} package/maofan/
```

编进固件的是这 4 个包：

| 包 | 作用 |
| --- | --- |
| `luci-theme-maofan` | 主题外壳（含 `/etc/uci-defaults/30-luci-theme-maofan`，开机自动把默认主题切成 Maofan） |
| `luci-app-maofan` | 首页仪表盘：KPI、连接流向图、终端抽屉、静态 IP、备份恢复、在线升级 |
| `maofan-data` | `maofan-collector` 采集器（ucode + procd，数据落 `/tmp`，默认 6 小时/跨天才写盘） |
| `maofan-stun` | 纯 C 静态 STUN 工具，NAT1~NAT4 探测用 |

`luci-theme-bootstrap` 保留在固件里做回退，其他主题（含 `luci-theme-openonu`）都不装。`packages/maofan-screen`（点阵屏）与 `luci-app-device-gateway` 没编。

## USB 打印（p910nd，raw 9100）

HG5585F 有两个 USB 口（丝印 `USB1` 是 USB2.0 口，`USB2` 是 USB3.0 口），公共 dtsi 里 `&usb0`/`&usb1` 都默认启用，主机侧 `kmod-usb3` 由设备包 `DEVICE_PACKAGES` 带入，所以再做 print server 只需加这三个包：

| 包 | 作用 |
| --- | --- |
| `kmod-usb-printer` | `usblp` 驱动，提供 `/dev/usb/lp0`（`/dev/usb/lpX`） |
| `p910nd` | raw 打印守护进程，默认 TCP **9100**，带 hotplug 脚本 |
| `luci-app-p910nd` | LuCI「服务 → USB 打印服务器」页面 |
| `usbutils` | `lsusb`，确认打印机是否被识别 |

插上打印机后 hotplug 脚本会自动读 `ieee1284_id`（厂商/型号/命令集），把 `device`、`enabled=1`、`bidirectional`、mDNS 广播都写进 `/etc/config/p910nd`，一般不需要手动配。要在页面上核对一遍：设备 `/dev/usb/lp0`、端口 `9100`、已启用。

> `kmod-usb-printer` 这一条有个坑：OpenWrt main 的 `package/kernel/linux/modules/usb.mk` 里写的是 `DEPENDS:=printer-support`，而 airoha target 并没有声明 `printer-support` 这个 feature，导致 `make defconfig` 会把这个 kmod 直接丢掉。所以 workflow 在 clone 完成后会 `sed` 把该依赖改成 `+kmod-usb-core`，并把 `CONFIG_PACKAGE_kmod-usb-printer=y` 做成硬校验（没选上就立刻失败，不浪费时间编译）。

Windows 加打印机：**添加打印机 → 我需要的打印机不在列表中 → 通过 TCP/IP 添加 → 地址填路由器 IP → 设备类型选「标准 TCP/IP 端口」→ 端口 9100**，驱动用打印机厂商原厂驱动（M7400 Pro 这类 GDI/主机型打印机的光栅化在 PC 端完成，raw 透传即可，路由器不用装 CUPS）。

只给 `192.168.1.0/24` 用：
- `/etc/config/p910nd` 里可以加 `option bind 192.168.1.1`，只在这个地址上监听；
- 再加一条防火墙通信规则，限制源 `192.168.1.0/24`、目标 `9100/tcp`，其余网段丢弃。

少数老打印机（HP LJ 1018/1020 那类）需要在插上时灌固件 blob，把 blob 按 `厂商_型号_vid_pid.bin` 命名放到 `/opt/p910nd_drivers/`，hotplug 会自动 `cat` 进 `lp0`；该目录已自动写进 `/etc/sysupgrade.conf` 保留。

## 配置里装了什么

- **PON/NPU 原生栈**：`luci-app-pon`、`airoha-pon-debug`、`luci-app-airoha-npu`（含 `/dev/mem` + busybox devmem，读 FE/PLL 状态）
- **DNS**：`dnsmasq-full`（前端 53）+ `smartdns`（后端，可挂 CN/EN 分组、DoT/DoH）
- **IPTV 无盒方案**：`omcproxy` + `msd_lite` + `luci-app-iptv`
- **转发**：FullCone、`kmod-nf-conntrack-bridge`、nft flowtable 硬件 offload、BBR、CAKE
- **维护工具**：`kmod-mtd-rw`、`ubi-utils`/`nand-utils`/`mtd-utils`、`i2c-tools`、`mdio-tools`、`ip-full`、`ethtool`、`iperf3`、`tcpdump-mini`、`zram-swap`
- **USB 打印**：`kmod-usb-printer` + `p910nd` + `luci-app-p910nd` + `usbutils`（raw 9100，插上自动识别）
- **主题/中文**：Maofan 四件套、`luci-ssl`、zh_Hans
- Wi-Fi（MT7916D）由设备包 `DEVICE_PACKAGES` 带入（`kmod-mt7915e`/`kmod-mt7916-firmware`/`wpad-openssl`），不在 config 里重复写

按需去掉的：dae/honk/tailscale/WireGuard/v2ray-geoip/geosite、samba4/wsdd2/hd-idle、block-mount 与 fs 驱动（`kmod-fs-ext4`/`ntfs3`/`exfat`）。

## 刷机注意

- 产物是 **UBI FIT `.itb`**，不是 `.bin`；走原厂/已解锁的 U-Boot 的 web 恢复页或 sysupgrade 都能用。
- 首次进 OpenONU 建议先刷 `recovery.itb`（initramfs，不落盘）验证网口和光口，再刷 `sysupgrade.itb` 落盘。
- 刷之前备份原厂分区：`factory`（含 PON/无线校准）、`bosa`/`ri` 等；HG5585F 的分区卷名要和上游 `an7581-fiberhome-ubi-parts.dtsi` 对得上。
- 光口异常时先看 `ubus call luci.pon status`（或 `/sys/kernel/debug/airoha-xpon-pon/frontend`）的 TX/RX/LOS，再决定是否重刷。
- 主题相关出问题（比如首页仪表盘空白）先看 `logread | grep maofan`，采集器没起来就 `/etc/init.d/maofan-collector restart`。
