# TGEEK OpenWrt Login 1.0.0-rc8

基于 RC7 的原生 BusyBox 兼容性修复候选版。桌面 75:25、手机全屏、底部居中、背景与 Logo 独立管理、浏览器高清压缩和 UCI/RPC 权限保持不变。仅登录页模板会替换；登录后的全局 CSS 不变。适用于 OpenWrt 24.10.x opkg；其他版本和 APK 未验证/构建。

## 安装
LuCI → 系统 → 软件包 → 上传 IPK，支持全新安装和 RC1～RC7 覆盖升级。建议保留 SSH 会话以防登录模板不兼容。安装自动检查命令能力、初始化插件图片目录 0755、修复普通图片 0644、刷新 rpcd。完成后退出并重新登录，强制刷新浏览器。通过 系统 → TGEEK 登录界面 → 选择图片 → 优化并应用。无需手动 chmod、安装 coreutils 或重启路由器。

## RC8 兼容性审计
- 审计范围：control/preinst、postinst、prerm；运行时相同维护脚本、restore.sh、preflight.sh、rpcd 图片后台、uci-defaults。核对 JavaScript、ACL、菜单 JSON。
- 对照 OpenWrt 24.10 默认 BusyBox 配置：https://raw.githubusercontent.com/openwrt/openwrt/openwrt-24.10/package/utils/busybox/Config-defaults.in 。使用默认启用的 cat、chmod、cp、hexdump、ls、mkdir、mv、rm、wc 和 ash 内建命令；uci/jsonfilter 是独立 OpenWrt 组件，jsonfilter 已声明依赖。移除脚本对 od、stat、install、find、dirname、tr 的调用（不影响 LuCI file.stat RPC）。
- 使用 hexdump -v -n 12 -e '1/1 "%02x"' 单命令读取图片头，不再通过管道掩盖读失败。缺少命令、读取失败、过短、真实签名不符分别报错。安装激活前实际探测该参数组合。
- 目录逐级检查符号链接，再初始化插件目录。仍拒绝非普通文件、符号链接、多硬链接、非法文件名和不匹配的长度。只修正插件目录中的图片，不放宽整机权限。
- 新备份采用临时清单后原子重命名；全新安装只备份 generic/bootstrap 两个目标，升级保留旧备份。激活失败尝试恢复安装前的原始登录模板。卸载恢复失败会明确返回错误。离线根目录安装不直接操作运行中系统；本版未提供离线镜像首次启动适配。
- 保留 RC7 上传后逐字节 HTTP 校验、浏览器图片解码、UCI 提交和旧图清理逻辑。ACL 不扩大。

## 实机验收与恢复
1. 安装后重新登录；分别上传 PNG/JPG/WebP 背景和 Logo，确认“已应用”。恢复默认后再次上传。
2. 退出登录检查桌面、手机端；检查重启后图片配置仍有效；检查覆盖升级、卸载恢复。
3. 若仍失败，请提供完整阶段错误。可选只读检查：`opkg status luci-app-tgeek-login`、`ubus -v list tgeek-login-image`、`uci show tgeek-login`。正常使用不需要这些命令。
4. 紧急恢复原始登录模板：`/usr/lib/tgeek-login/restore.sh`（保留 SSH 仅作为应急通道）。

## 本地测试范围
参见 TEST-RESULTS.txt。使用容器中的真实 BusyBox ash 和受限 PATH，缺少 od/stat/install/file/find/dirname/tr；测试路径重定向到临时目录，jsonfilter、uci 和 rpcd 服务为模拟，不代表真实 OpenWrt 运行环境。真实 rpcd/ubus ACL、LuCI 浏览器上传/HTTP、UCI 提交、opkg 安装和 Ucode 编译尚未实机验证。图片签名检查并非完整图片解码，浏览器仍执行内容与解码验证。
