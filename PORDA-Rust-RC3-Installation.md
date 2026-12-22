# PORDA Rust RC3 安装与验证

## macOS Apple Silicon

下载 `PORDA-2026.12.22-Rust-RC3-macOS-arm64.dmg`，将 `PORDA Rust.app` 拖入 Applications。也可使用单独的 `.pkg` 安装程序，将同一应用安装到 Applications，两种方式选择一种即可。已安装 Rust 测试版时先退出再替换。

数据目录为 `~/Library/Application Support/PORDA Rust`。卸载应用不应删除此目录。原 Python 版的数据和应用独立保留，无需整库迁移。此包为临时签名，未经过 Developer ID 签名和公证，PKG 未签名。

## Windows x64

运行 `PORDA-2026.12.22-Rust-RC3-Windows-x64-Setup.exe`，按中文向导选择目录并安装。默认安装位置沿用 Rust 内测版的当前用户目录，桌面和开始菜单快捷方式名为“泊达（Rust 内测）”。完成页默认不自动启动。

用户数据由 Electron 当前用户应用目录下的 `Windows-Rust-Lab` 管理，与安装目录分离。卸载器只删除安装清单中的程序文件，保留项目数据和安装目录中的额外文件。请勿把项目文件放进程序自身资源目录。此安装器未签名。

## 本轮验证与限制

Mac 安装包展开后逐文件比对、签名结构检查及只读 DMG 启动通过。Windows 在 Windows 11 的独立临时安装目录完成安装、同版本重装、快捷方式和卸载测试。已有 Rust 安装登记与快捷方式在测试时备份并恢复，未替换用户已安装程序。

Windows 后台应用测试运行于会话 0，实际桌面为会话 1。不能把这些检查作为前台鼠标拖放、屏幕授权或多显示器布局的验收。Mac 最低系统版本仅为构建目标，尚未逐版本实机测试。真实断电、跨卷、旧版库迁移和完整格式覆盖也未作为通过项。

下载后可用发布的 SHA256SUMS.txt 核对安装文件。校验一致用于核对文件完整性，不代表操作系统发布者签名。
