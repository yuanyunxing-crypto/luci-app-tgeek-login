# V1.3.1 权限修复测试
- 本地 Python 回归：PASS（模拟 0644 脚本首次配置、重复配置、缺失、符号链接、离线根目录）。
- SDK Makefile 明确 INSTALL_BIN 10 个文件、shell 语法和两套源载荷一致：PASS。
- 与 V1.3.0 比较：WWW 文件、sysauth.ut、UCI 配置未变。
- GitHub Actions：正式发布以双 SDK 构建成功为门槛；IPK 实际 data.tar 权限检查及 APK 格式检查随构建执行。
- 真实 OpenWrt 24/25 安装、升级、卸载：尚待验证。不得视为实机通过。

构建记录：https://github.com/yuanyunxing-crypto/luci-app-tgeek-login/actions/runs/50732939971
