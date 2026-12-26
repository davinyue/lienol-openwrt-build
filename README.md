# OpenWrt Auto Build

基于 [davinyue/lienol-openwrt](https://github.com/davinyue/lienol-openwrt)（`25.12` 分支）自动编译多平台 OpenWrt 固件并发布 GitHub Release 的工作流仓库。

## 支持平台

| 机型 / 平台 | 目标架构 | 工作流 | 配置文件 | 定时构建（北京时间） | 可选覆盖目录 |
| --- | --- | --- | --- | --- | --- |
| Redmi AX6 (`redmi_ax6-stock`) | `qualcommax/ipq807x` | `.github/workflows/build-redmi-ax6.yml` | `configs/redmi-ax6-stock.config` | 每周五 14:17 (`17 6 * * 5`) | `files/` |
| x86_64 (`generic`) | `x86/64` | `.github/workflows/build-x86-64.yml` | `configs/x86-64-generic.config` | 每周五 15:17 (`17 7 * * 5`) | `files-x86-64/` |
| 小米路由器 mini (`xiaomi_miwifi-mini`) | `ramips/mt7620` | `.github/workflows/build-xiaomi-miwifi-mini.yml` | `configs/xiaomi-miwifi-mini.config` | 每周五 16:17 (`17 8 * * 5`) | `files-xiaomi-miwifi-mini/` |

## 目录结构

- `.github/workflows/`：各平台独立的 GitHub Actions 构建与 Release 发布工作流
- `configs/`：由 `lienol-openwrt` 的 `./scripts/diffconfig.sh` 导出的精简配置（构建时通过 `make defconfig` 自动展开）
- `files/`、`files-x86-64/`、`files-xiaomi-miwifi-mini/`（可选）：若存在对应目录，构建时会自动复制到 `openwrt/files` 覆盖固件默认文件

## 触发方式

- **定时构建**：按上表时间自动触发，编译完成后上传 Artifact（保留 14 天）并发布 GitHub Release。
- **手动触发**：在仓库的 **Actions** 页面选择对应工作流（`Build Redmi AX6 Firmware`、`Build x86_64 Firmware` 或 `Build Xiaomi MiWiFi Mini Firmware`）点击 **Run workflow**，支持自定义源码分支（默认 `25.12`）及是否发布 Release（默认开启）。

> 说明：工作流均已声明 `permissions: contents: write`，直接使用内置 `GITHUB_TOKEN` 发布 Release，无需额外配置 PAT，且动态适配仓库名称变更。
>
> 注意：GitHub 对连续 **60 天** 无新提交的公开仓库会自动禁用定时工作流，如需长期自动构建请在 Actions 页面按需重新启用或保持仓库活跃。

## 更新配置

在本地 `lienol-openwrt` 仓库完成 `make menuconfig` 后，按当前目标平台导出对应配置文件并提交推送：

```bash
# 更新 Redmi AX6 配置
./scripts/diffconfig.sh > <本仓库路径>/configs/redmi-ax6-stock.config

# 更新 x86_64 配置
./scripts/diffconfig.sh > <本仓库路径>/configs/x86-64-generic.config

# 更新小米路由器 mini 配置
./scripts/diffconfig.sh > <本仓库路径>/configs/xiaomi-miwifi-mini.config
```
