# ponwrt-build

FiberHome **HG5585F-CU**（Airoha AN7581 / MT7916，联通版）光猫的 PonWrt 云编译仓库：GitHub Actions 拉取 PonWrt master，叠加 turbo 1.4GHz 超频补丁产出固件；已编译好的固件与引导件统一归档在 Release。

## 固件下载

> 已编译固件、救援镜像与 turbo FIP 都放在 Release 附件中（二进制不占用 git 历史）：
>
> **[Latest Release · hg5585f-cu-20261225](https://github.com/winer343/ponwrt-build/releases/tag/hg5585f-cu-20261225)**
>
> 每个文件的用途、大小、完整 SHA256、刷写与校验说明见该 Release 的发布说明。

### Release 资产分组

| 分组 | 文件 | 说明 |
|---|---|---|
| **PonWrt turbo 1.4G**（当前在用，内核 6.18.67 / r0-c2dec6d） | `ponwrt-turbo-1.4g-sysupgrade.itb` | 系统内升级包 |
|  | `ponwrt-turbo-1.4g-recovery.itb` | initramfs 救援镜像 |
|  | `ponwrt-turbo-1.4g-sha256sums.txt` | 镜像校验和 |
|  | `ponwrt-turbo-1.4g-20261225.zip` | 上述三件打包 |
| **PonWrt clean 纯净基线**（2026-12-22） | `ponwrt-clean-sysupgrade.itb` / `ponwrt-clean-recovery.itb` | 未叠加 turbo 补丁的纯净版，留档对照 |
|  | `ponwrt-clean-sha256sums.txt` / `ponwrt-clean-20261222.zip` | 校验和与打包 |
| **OpenONU 旧基线** r0-3382c1d（内核 6.18.66） | `openonu-r0-3382c1d-sysupgrade.itb` | 回退 / 救援升级包 |
|  | `openonu-r0-3382c1d-recovery.itb` | 救援镜像 |
| **turbo FIP / BL31**（引导级） | `an7581-bl31-u-boot-v2-turbo.fip` | 上机验证成功的 1.4G 引导整包 |
|  | `an7581-bl31-u-boot.fip` | 护栏未解锁旧版，回退对照 |
|  | `an7581-firstblock.bin` / `an7581-preloader.bin` | FIP 拆分块 |
|  | `002-tf-a-cpufreq-turbo-1400mhz.patch` | TF-A（BL31）超频补丁源码 |

## 仓库结构

```
.github/workflows/build-hg5585f.yml   # 云编译流水线（手动触发）
turbo/
  607-04-cpufreq-airoha-skip-silently-when-no-opp-table.patch  # 内核：无 OPP 表时静默退出
  607-05-pmdomain-airoha-support-safe-turbo-1400mhz.patch      # 内核：pmdomain turbo 护栏
  607-06-cpufreq-airoha-add-an7581-match.patch                 # 内核：cpufreq 匹配 an7581
  900-dts-an7581-turbo-1400mhz.patch                          # DTS：补 1250–1400MHz OPP 档
```

## 如何重新编译

1. 仓库页面 → **Actions** → 左侧 **Build PonWrt HG5585F** → **Run workflow**；
2. 选择参数：
   - `device`：目标设备 profile，默认 `fiberhome_hg5585f-cu`；
   - `with_rust`：是否保留 Shadowsocks-Rust（保留会多花 3 小时以上，默认否）；
   - `flavor`：`full` 全量 / `clean` 纯净版（去掉 passwall / rclone / tcpdump 等插件）；
3. 约 40–90 分钟后，在运行记录的 Artifacts 下载 `ponwrt-hg5585f-*.zip`。

> turbo 版会检出本仓库 `turbo/` 目录的 3 个内核补丁 + 1 个 DTS 补丁，补 1250 / 1300 / 1350 / 1400MHz 四档 turbo OPP（opp15-18）。

## 刷写与校验要点

- **常规升级**（已开机系统）：`sysupgrade -n <xxx-sysupgrade.itb>`（`-n` 表示不保留旧配置）。
- **救援镜像**：`*-recovery.itb` 为 initramfs 内存启动镜像，用于变砖 / 无法启动时恢复，不作为常规升级包。
- **校验完整性**：
  - Linux：`sha256sum -c <sha256sums.txt>`（sums 内为原始长名）；或对照 Release 说明手动 `sha256sum <file>`。
  - Windows：`Get-FileHash -Algorithm SHA256 <file>`。
- **1.4GHz 前提**：固件放开了 1.4G 档，但实际跑到 1.4G 必须配合 `an7581-bl31-u-boot-v2-turbo.fip`；BL31 未解锁时内核按护栏自动回落 1.2G，不会报错变砖。

## 风险与说明

- **FIP / BL31 属引导级操作**：刷写前务必备份现有 `fip`、`factory`、`provisioning`、`ubootenv` 等卷，并备好 TTL 串口 / 编程器，以防引导损坏无法自救。
- **PON 身份分区备份**（含 LOID / 序列号等敏感信息）不上传公开仓库。
