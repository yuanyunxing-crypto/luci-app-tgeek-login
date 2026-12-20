# TGEEK OpenWrt Login V1.3.0

基于用户提供的 V1.2.8 完整源码及 V1.2.9 IPK 实际载荷重建。保留 V1.2.9 的登录界面、设置页面、UCI 配置及 500 KB 目标智能壁纸压缩/画质保护逻辑，重点改进安装、升级、模板修复与卸载生命周期。

## 本版改进
- 首次安装备份 LuCI 公共 sysauth.ut 与已存在的 Bootstrap 模板。
- 备份清单幂等；升级不覆盖最初原生模板备份。
- 模板修复采用临时文件、原子替换和结果校验，失败回滚。
- 安装/升级后接管模板；增加一次性开机完整性检查，不使用常驻轮询。
- 提供 /usr/lib/tgeek-login/repair.sh，供 LuCI/luci-base 更新后手动恢复。
- 卸载按首次安装清单恢复原模板。

## 正式版兼容性验收要求

- OpenWrt 24.10 系列使用 IPK/opkg，25.12 系列及后续兼容版本使用 APK/apk；不绑定固件小版本或内核版本。
- 安装入口自动识别软件包管理器，拒绝格式不匹配或环境不明确的安装。
- 两种格式使用同一核心源码，保留现有登录 UI、UCI 配置及上传资源。
- 接管前检测 LuCI 模板、运行依赖及备份状态；不兼容时安全退出，失败时回滚，不破坏原生认证。
- SDK 版本仅为构建基线；架构无关须以实际包元数据及依赖验证为准。
- 上述为正式发布验收条件，并非当前候选包已经全部通过实机测试的声明。

## 构建状态
- OpenWrt 24.10：IPK 需使用匹配的 24.10 SDK/buildroot 构建。
- OpenWrt 25.12：必须使用目标 25.12 SDK/buildroot 构建原生 APK；严禁把 IPK 改名为 APK。
- CI 使用 24.10.8 与 25.12.6 x86/64 SDK 作为构建基线，不作为运行时版本限制。

## 文档
参见 INSTALL.md 与 TEST-RESULTS.md。

## CI 编译诊断

GitHub Actions 使用官方 OpenWrt SDK，24.10 与 25.12 分别生成 IPK/APK。SDK 编译启用详细输出（V=s）；只有两个平台均成功、产物格式检查通过后才会创建/更新 V1.3.0 Pre-release。SDK 版本是构建基线，不代表仅支持该补丁版本。


## SDK 构建目录修复

V1.3.0 构建使用独立的 `PKG_BUILD_DIR=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)`，避免与 OpenWrt SDK 为软件包创建的 `.pkgdir` staging 目录重叠。旧配置会导致 SDK 尝试把构建目录复制进自身子目录并失败。GitHub Actions 会在解包源码后应用此修复，并将修正后的完整源码归档到 Release。


Build fix note: the SDK workflow now applies the unique versioned build directory and verifies the exact Makefile assignment before compiling. The release source archive is repacked from the patched source tree so it matches the built packages.
