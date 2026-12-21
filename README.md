# TGEEK OpenWrt Login V1.3.1 — 正式权限修复版

> V1.3.1 正式发行：双平台官方 SDK 构建、IPK 权限回归及原始发布附件校验均已通过。真实设备安装、升级、登录和卸载仍需验证。

## 下载

- [V1.3.1 正式 Release](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/tag/v1.3.1)
- [OpenWrt 24.10 IPK](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.1/luci-app-tgeek-login_1.3.1_openwrt-24.10.8_x86_64.ipk)
- [OpenWrt 25.12 APK](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.1/luci-app-tgeek-login_1.3.1_openwrt-25.12.6_x86_64.apk)
- [完整构建源码](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.1/TGEEK-OpenWrt-Login-V1.3.1-source.tar.gz)
- [SHA256 校验清单](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.1/SHA256SUMS.txt)
- [安装、升级、卸载及恢复说明](INSTALL.md) · [测试结果](TEST-RESULTS.md)
- [双平台 SDK 构建记录](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/actions/runs/50732939971)

## 在线一键安装 / 覆盖升级（SSH）

复制整段命令到 OpenWrt SSH（root），自动识别 24.10/25.12 系列、选择 IPK/APK、下载并校验固定 SHA256 后安装。不需要先卸载、手工 chmod 或执行 opkg configure。安装前建议备份配置及图片，先在测试设备验证。

```sh
(
set -eu
BASE=https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.1
PREFIX=""  # GitHub 直连；加速方式见下文
[ "$(uname -m)" = x86_64 ] || { echo "此命令仅适用于 x86_64，请核实架构"; exit 1; }
REL=$(sed -n "s/^DISTRIB_RELEASE='\([^']*\)'$/\1/p" /etc/openwrt_release)
case "$REL" in
  24.10|24.10.*)
    command -v opkg >/dev/null && ! command -v apk >/dev/null || { echo "包管理器不匹配"; exit 1; }
    FILE=luci-app-tgeek-login_1.3.1_openwrt-24.10.8_x86_64.ipk
    SHA=e3448a64fe8d96d83c23c107e8bf688f7c27fa1c130af1559e8c095951bb96f8
    ;;
  25.12|25.12.*)
    command -v apk >/dev/null && ! command -v opkg >/dev/null || { echo "包管理器不匹配"; exit 1; }
    FILE=luci-app-tgeek-login_1.3.1_openwrt-25.12.6_x86_64.apk
    SHA=cf5fe3d58f2a188a28548e99508adc4e53ae084931b8dbb6d64aab7a2795b468
    ;;
  *) echo "未验证的 OpenWrt 版本：$REL"; exit 1 ;;
esac
DIR=$(mktemp -d /tmp/tgeek-login.XXXXXX)
trap 'rm -rf "$DIR"' 0
cd "$DIR"
URL="${PREFIX}$BASE/$FILE"
if command -v curl >/dev/null 2>&1; then
  curl -fLsS --connect-timeout 15 --max-time 180 --retry 2 -o "$FILE" "$URL"
else
  wget -T 180 -O "$FILE" "$URL"
fi
printf '%s  %s\n' "$SHA" "$FILE" | sha256sum -c -
case "$FILE" in
  *.ipk) opkg install "$DIR/$FILE" ;;
  *.apk) apk add --allow-untrusted "$DIR/$FILE" ;;
esac
echo "TGEEK Login V1.3.1 安装命令已成功完成"
)
```

### GitHub 加速下载

直连失败时，可将上述命令中 `PREFIX=""` 改成 `PREFIX="https://gh-proxy.com/"` 后重新执行整段命令。此为第三方加速示例，服务及可用性不受 TGEEK 控制，未在本次实测；也可使用自己信任的兼容 GitHub 下载代理。固定 SHA256 必须保持不变，校验失败立即停止，不关闭 TLS 校验，不使用来源不明的安装脚本。

### 安装说明

- 24.10 系列使用 IPK；25.12 系列使用原生 APK。本命令限定已构建的 x86_64 平台，其他架构及未来系统版本需单独确认。
- 25.12 的 `--allow-untrusted` 用于本地下载的 APK；本版本未验证 TGEEK 签名信任链，固定 SHA256 校验不能代替独立签名验证。若使用已受信任的签名软件源，则优先使用正常仓库安装方式。
- 如依赖缺失，先检查软件源和网络；可按系统执行 `opkg update` 或 `apk update`，然后重新执行安装命令。不强制覆盖、不跳过依赖、不使用不匹配的包。
- 安装成功后退出 LuCI，刷新或使用无痕窗口重新打开登录页，检查 TGEEK 登录界面及原有壁纸、Logo 和参数。

## 修复范围

- 修复 OpenWrt 24.10 在配置登录插件时 preflight.sh Permission denied（126），并导致 TGEEK UI 安装连带失败的问题。
- SDK 打包使用 INSTALL_BIN 显式保证 10 个运行脚本的 0755 权限。
- 安装通过 /bin/sh 启动，执行前自动修正插件专属脚本权限；拒绝缺失或符号链接文件，允许已执行移除的 uci-defaults 脚本不存在。
- 卸载、开机修复入口同样使用 /bin/sh 调用脚本。
- 保留现有 UCI、壁纸库、Logo、页面布局、原生认证以及备份恢复机制；不修改 TGEEK UI 主程序。

24.10.8 与 25.12.6 x86/64 SDK 为构建基线，不是运行时小版本限制。APK 使用 SDK 原生格式，未验证 TGEEK 私钥签名与信任链；安装方式见文档。构建源码归档保持原编译快照不变，发布文档以正式 Release 为准。

历史版本：[V1.3.0](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/tag/v1.3.0) · [V1.2.9](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/tag/V1.2.9)
