# TGEEK Login V1.3.1 安装与升级说明

> V1.3.1 权限修复正式发行以 Release 的双平台构建校验为准。先在测试设备验证；不要在未备份的生产路由器上直接升级。

## 安装前备份（建议）

更新不会主动清除原有 UCI、壁纸和 Logo，不建议先卸载旧版。生产设备升级前通过 LuCI 系统备份导出配置，同时将 `/etc/config/tgeek-login`、`/www/luci-static/tgeek-login/uploads/` 和 `/etc/tgeek-login/backup/` 备份到外部安全位置（存在时）。不要删除原始模板备份。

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


## 离线安装 / LuCI 上传与 SHA256 校验

[GitHub Releases](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases) 中选择 V1.3.1 正式发行。下载对应安装包及 SHA256SUMS.txt，将文件放在同一目录，核对安装包 SHA256 与清单对应行后再上传路由器。

- [24.10 IPK](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.1/luci-app-tgeek-login_1.3.1_openwrt-24.10.8_x86_64.ipk)
- [25.12 APK](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.1/luci-app-tgeek-login_1.3.1_openwrt-25.12.6_x86_64.apk)
- [SHA256SUMS.txt](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.1/SHA256SUMS.txt)

LuCI：系统 → 软件包（软件包管理器）→ 上传软件包 → 选择对应格式 → 安装。若 APK 未受系统信任且界面不提供允许未受信任包的选项，使用上面的 SSH 方式；不要关闭全局签名校验。

文件名中的 SDK 版本和 x86_64 仅代表 CI 构建基线；其他架构需确认包元数据和运行依赖，不等于已实机验证。

## OpenWrt 24.10（IPK / opkg）

覆盖升级，不要先卸载旧版本。可以在 LuCI 软件包管理器上传与系统匹配的安装包；SSH 安装命令如下：

```sh
sysupgrade -b /tmp/tgeek-login-before-1.3.1.tar.gz
cp -p /usr/share/ucode/luci/template/sysauth.ut /root/sysauth.ut.pre-1.3.1
opkg install /tmp/luci-app-tgeek-login_1.3.1_openwrt-24.10.8_x86_64.ipk
```

## OpenWrt 25.12（原生 APK / apk）

CI 使用 OpenWrt 25.12.6 x86/64 SDK 构建原生 APK；该版本是构建基线，不是安装版本限制。不要将 IPK 改名为 APK。构建完成后，以 CI Artifact/Release 提供的真实 APK 文件名为准：

```sh
apk add --allow-untrusted /tmp/luci-app-tgeek-login_1.3.1_openwrt-25.12.6_x86_64.apk
```

如果软件包已由可信软件源签名并索引，应优先使用正常仓库安装方式，不需要 --allow-untrusted。

## 安装后验证（24.10 / 25.12）

安装脚本自动修正插件专属执行文件权限，无需手动 chmod 或 opkg configure。下面为可选验收，不是安装必需步骤。

```sh
/usr/lib/tgeek-login/repair.sh
cmp -s /usr/lib/tgeek-login/sysauth.ut /usr/share/ucode/luci/template/sysauth.ut
printf 'template_cmp_exit=%s\n' "$?"
/etc/init.d/tgeek-login-guard enabled; echo "guard_enabled_exit=$?"
```

浏览器使用无痕窗口重新打开 LuCI 登录页，确认 TGEEK 页面、背景和 Logo 正常。

## luci-base 更新后

如果更新后登录模板被覆盖，可执行：

```sh
/usr/lib/tgeek-login/repair.sh
rm -f /tmp/luci-indexcache*
```

本版提供一次性开机完整性检查。没有在目标系统验证到可靠的包事务后置钩子前，不宣称 luci-base 更新完成瞬间自动触发修复。

## 卸载与恢复

先备份用户配置及上传资源：

```sh
cp -a /etc/config/tgeek-login /root/tgeek-login.config.backup
cp -a /www/luci-static/tgeek-login/uploads /root/tgeek-login-uploads.backup
```

按系统版本卸载：

```sh
# OpenWrt 24.10
opkg remove luci-app-tgeek-login

# OpenWrt 25.12
apk del luci-app-tgeek-login
```

卸载脚本按首次安装时的备份清单恢复模板。不要手工删除 /etc/tgeek-login/backup/ 中的 manifest 和 files。

## 兼容性边界
- 24.10 使用 IPK/opkg；25.12 使用 OpenWrt SDK 生成的原生 APK。
- 不绑定固件小版本或内核版本；其他架构须核实包元数据为架构无关且依赖可用。未来版本须验证 LuCI 兼容性。
- CI 构建成功且 APK 资产存在后，才视为 APK 构建完成；真实设备安装、登录、升级和卸载仍需验收。

## 安装前只读检查（双平台）

```sh
cat /etc/openwrt_release
if command -v apk >/dev/null && ! command -v opkg >/dev/null; then
  echo 'APK / apk'
  apk info -e luci-base rpcd-mod-file jsonfilter
elif command -v opkg >/dev/null && ! command -v apk >/dev/null; then
  echo 'IPK / opkg'
  opkg list-installed | grep -E '^(luci-base|rpcd-mod-file|jsonfilter) '
else
  echo '软件包管理器不明确，停止安装并检查环境'
fi
ls -l /usr/share/ucode/luci/template/sysauth.ut
```

正式版验收必须确认自动识别、依赖及模板检测、失败回滚、原生认证可用，以及升级保留 UCI 和上传资源。以上检查不替代安装程序内部保护；正式发行仍需实机验证。

