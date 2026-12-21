# TGEEK OpenWrt Login V1.3.1 — 权限修复候选版

以 V1.3.0 正式版为基线。针对 OpenWrt 24.10 安装后 preflight.sh Permission denied（126）、导致 TGEEK UI 联合升级报错的问题。

- SDK 安装规则逐一使用 INSTALL_BIN 固定 10 个运行脚本的 0755 权限。
- 包管理器 postinst 通过 /bin/sh 进入；运行前自动校正插件专属脚本权限，拒绝缺失或符号链接文件；已被执行删除的 uci-defaults 脚本允许不存在。
- 卸载和开机修复入口通过 /bin/sh 调用脚本。
- 保留现有 UCI、壁纸及 Logo、页面布局、原生认证与原备份机制。
- 本地回归测试覆盖 0644 文件、重复配置、缺失文件、符号链接、离线根目录；CI 检验实际 IPK 数据归档权限。

目标：OpenWrt 24.10 IPK、25.12 APK（官方 SDK）。构建与实机验证分别记录；未经实机验证不标为稳定版。

[安装说明](INSTALL.md) · [测试说明](TEST-RESULTS.md)

[V1.3.0 原正式版](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/tag/v1.3.0)
