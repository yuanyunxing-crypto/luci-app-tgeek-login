# TGEEK OpenWrt Login V1.3.1 — 正式权限修复版

> V1.3.1 正式发布流程：仅在双平台官方 SDK 构建、IPK 权限回归与发布附件校验成功后转为正式 Release。真实设备安装、升级、登录和卸载仍需验证。

## 下载

- [V1.3.1 正式 Release](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/tag/v1.3.1)
- [OpenWrt 24.10 IPK](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.1/luci-app-tgeek-login_1.3.1_openwrt-24.10.8_x86_64.ipk)
- [OpenWrt 25.12 APK](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.1/luci-app-tgeek-login_1.3.1_openwrt-25.12.6_x86_64.apk)
- [完整构建源码](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.1/TGEEK-OpenWrt-Login-V1.3.1-source.tar.gz)
- [SHA256 校验清单](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.1/SHA256SUMS.txt)
- [安装、升级、卸载及恢复说明](INSTALL.md) · [测试结果](TEST-RESULTS.md)
- [双平台 SDK 构建记录](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/actions/runs/50732939971)

## 修复范围

- 修复 OpenWrt 24.10 在配置登录插件时 preflight.sh Permission denied（126），并导致 TGEEK UI 安装连带失败的问题。
- SDK 打包使用 INSTALL_BIN 显式保证 10 个运行脚本的 0755 权限。
- 安装通过 /bin/sh 启动，执行前自动修正插件专属脚本权限；拒绝缺失或符号链接文件，允许已执行移除的 uci-defaults 脚本不存在。
- 卸载、开机修复入口同样使用 /bin/sh 调用脚本。
- 保留现有 UCI、壁纸库、Logo、页面布局、原生认证以及备份恢复机制；不修改 TGEEK UI 主程序。

24.10.8 与 25.12.6 x86/64 SDK 为构建基线，不是运行时小版本限制。APK 使用 SDK 原生格式，未验证 TGEEK 私钥签名与信任链；安装方式见文档。构建源码归档保持原编译快照不变，发布文档以正式 Release 为准。

历史版本：[V1.3.0](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/tag/v1.3.0) · [V1.2.9](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/tag/V1.2.9)
