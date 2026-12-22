# PORDA · 泊达

本地无限画板文件管理与采集工作台，用真实文件和文件夹组织资料，画板保留空间位置、注释、分组和连线。

**最新 Rust 测试版 RC3，2026.12.22，支持 macOS Apple Silicon 与 Windows x64。**

[下载 Rust RC3 安装包](https://github.com/Acho001/PORDA/releases/tag/v2026.12.22-rust-rc3) · [安装与验收范围](PORDA-Rust-RC3-Installation.md) · [本版更新与限制](PORDA-Rust-RC3-Release-Notes.md)

Mac 提供 DMG 与 PKG，两种方式选择一种即可。Windows 提供中文安装向导。Rust 测试版独立安装与存储，不做整库迁移。安装包尚未完成正式发布者签名及 Apple 公证，完整格式转换与前台拖放仍有验收缺口。请使用资料副本试用。

原 Python 版仍保留 [Mac 2026.11.04.1](https://github.com/Acho001/PORDA/releases/tag/v2026.11.04.1) 与 [Windows 2026.10.13.1](https://github.com/Acho001/PORDA/releases/tag/v2026.10.13.1)。旧版文档描述对应历史包，不代表 Rust 版已有相同功能覆盖。

本仓库只发布安装包、更新说明、许可和校验信息，完整私有应用源码与用户资料不在公开发行范围内。

## 公开发行范围与许可


PORDA 采用 [PolyForm Noncommercial License 1.0.0](LICENSE)：**非商业用途免费使用；不在许可证允许范围内的商业用途，须事先取得权利人的单独授权。** 商业授权事宜请通过 [GitHub Issues](https://github.com/Acho001/PORDA/issues) 联系维护者。具体允许用途、复制、修改、分发及免责声明以英文许可证原文为准。

本许可适用于本仓库的项目自有文件、当前主分支的 [PORDA Canvas Agent Skill](portdepot-canvas-agent/LICENSE)，以及自本次许可声明起提供的 PORDA 应用二进制发行物。本仓库提供 Windows 和 macOS 测试安装包，尚未公开应用源代码。第三方组件仍按各自的许可证授权；用户自己的项目、素材和导出内容不因使用本应用而适用本许可证。

许可变更日期：**2026-10-01**。本次变更不撤销此前已授予的许可；历史 Release ZIP 和安装包内已明确按 MIT 发布的 Skill 文件继续适用其随附的 MIT 许可证。

PolyForm Noncommercial 是限制商业用途的源码可见许可证，不属于 OSI 定义的开源许可证。

##### 可信时间戳存证信息

| 项目 | 信息 |
| --- | --- |
| 证书编号 | `TSA-01-20261001184483245` |
| 时间戳认证码 | `F940563D6514D6762259347A97451217904A33B0D3D1F9F401D106DAB97BA637` |
| 时间戳签发时间 | 2026-10-01 17:18:39 (UTC+8) |

以上登记信息由项目维护者提供；具体认证文件及范围以认证证书和对应原始文件为准。本记录作为软件材料的存证说明，使用授权仍按上述许可证执行。



---

## English

**PORDA / 泊达** is a local canvas file manager and collection workspace, formerly Port Depot. Real files stay in real folders; the canvas stores layout, notes, spatial groups and connections.

**Latest macOS test release: 2026.11.04.1, app 1.1.9, Apple silicon, macOS 14+. Windows remains 2026.10.13.1 / 1.1.6.**

This Mac update uses a direct Filee-style radial format picker without search, resolves image annotation/context-menu and scroll conflicts, and reduces redundant canvas work through frame scheduling, retained connector/minimap layers and dimension caching. Real files, original preservation, undo and the circular folder-sync button remain authoritative. Includes Filee CLI 2.2.0 and compatible official 7-Zip 26.05; no separate Filee GUI, Python or .NET is required. Optional large engines are not all bundled.

Download the [2026.11.04.1 Mac DMG](https://github.com/Acho001/PORDA/releases/tag/v2026.11.04.1); Windows users continue to use the [previous Windows release](https://github.com/Acho001/PORDA/releases/tag/v2026.10.13.1). Quit PORDA and replace the single PORDA.app in Applications. Keep `~/Library/Application Support/Port Depot` to preserve your data. This Mac build is ad-hoc signed and not notarized.

Validation passed 51 filesystem tests, 141 connector cases, state tests, 30 packaged checks, 12 existing interactions, annotation/conversion regressions and 14 targeted native WKWebView checks with synthetic data. Native format selection, real JPG conversion/undo, Chinese annotation input and connector editing were exercised. Temporary validation apps were removed; the existing installed application was not replaced. Synthetic Chrome benchmarks show a substantial improvement at 1,000 nodes; 5,000-node loading/zoom/drag still has limitations. These are not native FPS guarantees. No physical macOS 14 test, exhaustive format sweep, native screenshot or Finder-gesture rerun. Windows was not rebuilt. See the scope and performance reports.

### Public distribution scope and license


PORDA uses the [PolyForm Noncommercial License 1.0.0](LICENSE): **noncommercial use is free; commercial purposes outside the license's permitted uses require prior, separate authorization from the rights holder.** Contact the maintainer through [GitHub Issues](https://github.com/Acho001/PORDA/issues) about commercial licensing. The English license text governs permitted purposes, copying, modification, distribution, and disclaimers.

This license covers project-owned files in this repository, the [PORDA Canvas Agent Skill](portdepot-canvas-agent/LICENSE) on the current main branch, and PORDA application binaries offered from this licensing notice onward. This repository provides Windows and macOS test installers; application source code is not currently published. Third-party components retain their own licenses. Users' own projects, assets, and exports do not become subject to this license merely through use of the application.

License change date: **2026-10-01**. This change does not revoke previously granted licenses. Skill files explicitly released under MIT in historical Release ZIPs and installers remain under their bundled MIT license.

PolyForm Noncommercial is a source-available license restricting commercial use, rather than an open-source license under the OSI definition.

##### Trusted timestamp record

| Field | Value |
| --- | --- |
| Certificate number | `TSA-01-20261001184483245` |
| Timestamp authentication code | `F940563D6514D6762259347A97451217904A33B0D3D1F9F401D106DAB97BA637` |
| Timestamp issued at | 2026-10-01 17:18:39 (UTC+8) |

These registration details were supplied by the project maintainer. The certified files and scope are determined by the certificate and its corresponding original files. This record documents the timestamp evidence for the software materials; usage rights remain governed by the license above.
