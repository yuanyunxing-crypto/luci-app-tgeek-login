# TGEEK OpenWrt Login V1.3.0

> **V1.3.0 正式发行。** 两个官方 OpenWrt SDK 构建及发布校验已通过（Actions #8）；真实设备安装、升级、登录、卸载验收尚未记录，建议先在测试路由器试装。

## 下载与文档

- [V1.3.0 正式 Release — 安装包、源码、SHA256 与发布说明](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/tag/v1.3.0)
- [安装、升级、卸载与恢复文档](INSTALL.md)
- [测试结果与兼容性边界](TEST-RESULTS.md)
- [完整 V1.3.0 源码归档](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.0/TGEEK-OpenWrt-Login-V1.3.0-source.tar.gz)
- [SHA256 校验文件](SHA256SUMS.txt)
- [V1.3.0 开发分支](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/tree/dev/v1.3.0-openwrt-25-apk) · [双平台构建记录](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/actions/runs/50652094689)

| 目标系统 | 软件包 | 构建基线 |
|---|---|---|
| OpenWrt 24.10 系列 | [IPK（opkg）](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.0/luci-app-tgeek-login_1.3.0_openwrt-24.10.8_x86_64.ipk) | 24.10.8 x86/64 SDK |
| OpenWrt 25.12 系列 | [APK（apk）](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/download/v1.3.0/luci-app-tgeek-login_1.3.0_openwrt-25.12.6_x86_64.apk) | 25.12.6 x86/64 SDK |

以上为目标兼容范围，不表示未来版本已验证。请按设备实际包管理器和依赖选择安装包。

### 历史版本

- [V1.2.9](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/tag/V1.2.9)：保留既有 IPK、APK 与公钥。
- [V1.2.6](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/tag/V1.2.6)：[原始首页文档](docs/history/V1.2.6-README.md)。
- [V1.0.0-rc8](https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/releases/tag/v1.0.0-rc8)。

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
- OpenWrt 24.10.8 x86/64：官方 SDK IPK 构建及产物检查通过。
- OpenWrt 25.12.6 x86/64：官方 SDK 原生 APK 构建及产物检查通过。
- Actions #8 发布任务成功，两个安装包来自同一源码提交 `cb7dd2ef88c237dac1c6971fc31917e14f9dce22`。
- CI 使用 24.10.8 与 25.12.6 x86/64 SDK 作为构建基线，不作为运行时版本限制。

## CI 编译诊断

GitHub Actions 使用官方 OpenWrt SDK，24.10 与 25.12 分别生成 IPK/APK。SDK 编译启用详细输出（V=s）；双平台均已成功、产物格式检查通过。正式 Release 保留原构建安装包和源码归档，发布后更新的文档以 Release 附件及 main 为准。SDK 版本是构建基线，不代表仅支持该补丁版本。


## SDK 打包修复（第 6 次失败后）

两个 SDK 的日志均显示安装规则将整个 PKG_BUILD_DIR 复制进自身的 .pkgdir，修改构建目录名不能解决。源码 Makefile 现在仅从 openwrt-package/files/ 安装文件，排除 SDK 内部目录与标记。UCI 配置已声明为 conffile，运行脚本执行权限已修正。CI 使用归档中的真实 Makefile，不临时篡改源码；两个平台产物与同一份完整归档共同发布。

构建通过不等于实机验收通过，仍需在测试设备验证登录、升级保留配置、卸载恢复及安全退出。
