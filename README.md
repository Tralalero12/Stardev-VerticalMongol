# 星露谷物语 · 传统蒙古文竖排

献给想用母语在星露谷种田的额吉、阿爸和老乡们。

**[下载蒙文 MOD · 013](https://raw.githubusercontent.com/Tralalero12/Stardev-VerticalMongol/HEAD/Stardev-VerticalMongol-013-Win64.zip)**　｜　[下载 SMAPI 4.3.2 运行文件](https://raw.githubusercontent.com/Tralalero12/Stardev-VerticalMongol/HEAD/SMAPI-4.3.2-Windows.zip)　｜　[SMAPI 官方安装包](https://github.com/Pathoschild/SMAPI/releases/tag/4.3.2)

Windows 10 / 11 64 位 · 按 Steam 版 1.6.15 制作 · 需 SMAPI 4.3.2 或兼容新版。包含 15,836 条译文和竖排显示，部分文字仍可能回退到原文。非官方社区翻译，需自备游戏。

## 让 AI 帮你安装

保存并退出游戏。点下面代码框右上角的复制按钮，把整段发给能下载文件、操作你电脑的 AI 助手。普通网页聊天无法直接安装。

```text
请在我的 Windows 电脑上安装《星露谷物语》传统蒙古文 MOD 013，缺少 SMAPI 时一并安装。
项目 https://github.com/Tralalero12/Stardev-VerticalMongol
仅使用下面两个 ZIP，下载后先校验 SHA-256。校验失败请停止。
蒙文 MOD  https://raw.githubusercontent.com/Tralalero12/Stardev-VerticalMongol/HEAD/Stardev-VerticalMongol-013-Win64.zip
SHA-256  ba56648891f0fbe41811b05297c17da7d8f279e49209b5bc62d9f78cf339e1d7
SMAPI  https://raw.githubusercontent.com/Tralalero12/Stardev-VerticalMongol/HEAD/SMAPI-4.3.2-Windows.zip
SHA-256  beb4dadb93db372f69073a0138185f39965a7eeae8b9bf64d1e2480e9edb6516
通过 Steam 游戏库定位游戏目录，核对 Stardew Valley.exe 和游戏版本。仅在 Windows x64 游戏 1.6.15 且游戏已退出时自动安装。目录有歧义、文件冲突或版本不匹配时先告诉我。
保留已安装且兼容的 SMAPI 4.3.2 或新版。全新安装时将 SMAPI 包中除 Mods 目录外的运行文件放入游戏根目录，保留已有 steam_appid.txt，将游戏目录的 Stardew Valley.deps.json 复制一份命名为 StardewModdingAPI.deps.json，保留原件。遇到旧版或残缺的 SMAPI 时停止并说明原因。
先在 Mods 外备份同名旧补丁。把蒙文包内的 VerticalScript 文件夹放到游戏的 Mods 目录，升级保留原 config.json。避免重复安装 UniqueID 为 VerticalScript.Mongol 的模组。失败时还原本次改动。
不要创建快捷方式、修改 Steam 启动项、动存档或其他模组，也不要运行安装脚本或启动游戏。检查 SMAPI、Mods/VerticalScript/manifest.json、主 DLL、native/libHarfBuzzSharp.dll、locale/mn-Mong.tsv 和系统 Mongolian Baiti 字体。核对安装文件与压缩包，最后告诉我结果和 StardewModdingAPI.exe 的完整路径。
```

## 手动安装

1. 已有兼容的 SMAPI 可跳到第 2 步。否则从上方官方发布页下载 `SMAPI-4.3.2-installer.zip`，解压后运行官方的 `install on Windows.bat`，按提示安装。这里提供的独立运行文件包供 AI 或熟悉手动安装的玩家使用。
2. 在 Steam 库右键游戏，选择「管理 → 浏览本地文件」。解压上方**蒙文 MOD**，把 `VerticalScript` 文件夹放进 `Mods`。升级前把旧版备份到 `Mods` 之外，保留自定义配置。
3. 确认路径是 `Stardew Valley/Mods/VerticalScript/manifest.json`。双击游戏目录里的 `StardewModdingAPI.exe` 启动，建议基础语言选简体中文。按 **F7** 切换竖排。

缺少字体时，请在 Windows 的「可选功能」中添加蒙古文补充字体（Mongolian Baiti）并重启游戏。卸载蒙文补丁只需退出游戏，把 `VerticalScript` 移出 `Mods`。

## 文件来源

蒙文包是标准 SMAPI 模组，包含翻译、配置、渲染 DLL 和许可文件，无自制安装器。为兼容旧版，保留原文件夹名和模组 ID。

SMAPI 运行包是官方 4.3.2 安装包里的 `internal/windows/install.dat` 原样改名为 ZIP，包含官方附带的两个可选模组。上面的 AI 安装方式跳过它们。可对比官方安装包中的该文件核验。SMAPI 由 Pathoschild 及贡献者开发，见 [许可](SMAPI-LICENSE.txt) 和 [对应源码](https://github.com/Pathoschild/SMAPI/tree/4.3.2)。HarfBuzzSharp 的许可和第三方声明位于蒙文包的 `native` 文件夹。
