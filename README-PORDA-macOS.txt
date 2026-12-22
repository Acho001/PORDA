历史普通版安装说明。Rust RC3 请参阅 PORDA-Rust-RC3-Installation.md。

PORDA · 泊达 — macOS 2026.11.04.1 / 应用版本 1.1.9

Apple Silicon（M系列芯片），macOS14或更新。
退出PORDA，打开DMG，将PORDA.app拖入“应用程序”并替换旧版。仅保留一个应用入口。
用户数据继续位于 ~/Library/Application Support/Port Depot；更新时不要删除该目录。

本版：环形格式选择，图片注释/右键菜单与滚轮冲突修复，大画板重绘优化。真实文件、原件保留、撤销和目录同步不变。
自带Filee CLI 2.2.0与兼容7-Zip，无需另装Filee GUI、Python或.NET。格式取决于实际本地引擎，大型可选引擎未全部打包。

51项文件回归、141项连接算法、30项包内检查和14项针对性Mac原生检查通过。性能与范围限制见同版本说明；五千节点加载、缩放、拖动仍有压力。
此包ad-hoc签名、未Apple公证。核对发布来源和SHA256。Windows本轮暂停。

English: Apple silicon / macOS14+. Quit PORDA and replace the single PORDA.app in Applications, keeping the existing data directory. This update includes direct radial format selection, annotation/menu fixes and less redundant canvas work. See the validation and performance reports. Ad-hoc signed, not notarized; Windows unchanged.

https://github.com/Acho001/PORDA/releases/tag/v2026.11.04.1
