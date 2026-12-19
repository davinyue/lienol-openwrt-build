# openwrt-redmi-ax6

基于 [davinyue/lienol-openwrt](https://github.com/davinyue/lienol-openwrt)（`25.12` 分支）自动编译红米 AX6（`qualcommax/ipq807x`，`redmi_ax6-stock`）OpenWrt 固件的 GitHub Actions 仓库。

## 目录结构

- `.github/workflows/build-redmi-ax6.yml`：自动构建与 Release 发布工作流
- `configs/redmi-ax6-stock.config`：由 `lienol-openwrt` 的 `./scripts/diffconfig.sh` 导出的精简配置（构建时通过 `make defconfig` 自动展开）
- `files/`（可选）：若存在该目录，构建时会自动复制到 `openwrt/files` 覆盖固件默认文件

## 触发方式

- **定时构建**：每周一北京时间 04:00（`cron: '0 20 * * 0'`）自动触发并发布 GitHub Release。
- **手动触发**：在仓库的 **Actions -> Build Redmi AX6 Firmware -> Run workflow** 中手动运行，可自定义源码分支（默认 `25.12`）以及是否发布 Release（默认开启）。

> 说明：工作流已声明 `permissions: contents: write`，直接使用内置 `GITHUB_TOKEN` 发布 Release，无需额外配置 PAT。
>
> 注意：GitHub 对连续 **60 天** 无新提交的公开仓库会自动禁用定时工作流，如需长期自动构建请在 Actions 页面按需重新启用或保持仓库活跃。

## 更新配置

在本地 `lienol-openwrt` 仓库执行 `make menuconfig` 调整完配置后，导出并覆盖配置文件即可：

```bash
cd /home/data/openwrt/lienol-openwrt
./scripts/diffconfig.sh > /home/davinyue/data/openwrt/openwrt-redmi-ax6/configs/redmi-ax6-stock.config
```
