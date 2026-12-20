# TGEEK OpenWrt Login V1.3.0

基于用户提供的 V1.2.8 完整源码及 V1.2.9 IPK 实际载荷重建。保留 V1.2.9 的登录界面、设置页面、UCI 配置及 500 KB 目标智能壁纸压缩/画质保护逻辑，重点改进安装、升级、模板修复与卸载生命周期。

## 本版改进
- 首次安装备份 LuCI 公共 sysauth.ut 与已存在的 Bootstrap 模板。
- 备份清单幂等；升级不覆盖最初原生模板备份。
- 模板修复采用临时文件、原子替换和结果校验，失败回滚。
- 安装/升级后接管模板；增加一次性开机完整性检查，不使用常驻轮询。
- 提供 /usr/lib/tgeek-login/repair.sh，供 LuCI/luci-base 更新后手动恢复。
- 卸载按首次安装清单恢复原模板。

## 构建状态
- OpenWrt 24.10：IPK 需使用匹配的 24.10 SDK/buildroot 构建。
- OpenWrt 25.12：必须使用目标 25.12 SDK/buildroot 构建原生 APK；严禁把 IPK 改名为 APK。
- 25.12 x86/64 设备应使用 OpenWrt 25.12.6 x86/64 SDK。

## 文档
参见 INSTALL.md 与 TEST-RESULTS.md。