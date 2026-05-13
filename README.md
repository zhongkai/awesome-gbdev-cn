# Awesome Game Boy Development 中文导读

> 本项目是 [gbdev/awesome-gbdev](https://github.com/gbdev/awesome-gbdev) 的**非官方中文导读**。
> 原项目由 [@avivace](https://github.com/avivace) 发起并由 gbdev 社区维护，授权协议为 **GPLv3**。
> 本项目不搬运原列表的具体条目，而是为中文开发者提供分类说明、学习路径和索引链接，帮助你快速找到原项目中对应的资源。
>
> 建议在阅读本文的同时，配合原仓库一起使用：[gbdev/awesome-gbdev](https://github.com/gbdev/awesome-gbdev)

---

## 这是什么？

[Awesome Game Boy Development](https://github.com/gbdev/awesome-gbdev) 是一份面向任天堂 **Game Boy (GB)** 与 **Game Boy Color (GBC)** 的开发资源精选列表，覆盖了文档、模拟器、汇编/C 开发工具链、音乐驱动、拆包逆向、开源 Homebrew 游戏、Game Boy Camera、相关硬件项目等几乎所有方向。

本仓库的定位是：

- **用中文讲清楚"每个分类里都有什么、该从哪看起"**；
- **对链接本身，跳转回原仓库对应锚点**，保留原作者的策展成果；
- **补充一些适合中国大陆读者的上下文**（例如访问受限时的备选镜像、中文社区指引等）。

> ⚠️ Game Boy Advance (GBA) 与 Game Boy / Game Boy Color 是不同主机，GBA 的开发资源请看另一份列表：[awesome-gbadev](https://github.com/gbdev/awesome-gbadev)。

## 新手路线建议

如果你是第一次接触 Game Boy 开发，建议大致按以下顺序切入：

1. **了解硬件概貌** —— 先看两份视频/演讲打底：*The Ultimate Game Boy Talk*（33C3）与 *The Game Boy, a hardware autopsy* 系列。链接见原项目 [Introduction](https://github.com/gbdev/awesome-gbdev#introduction) 小节。
2. **查文档时认准 Pan Docs** —— [Pan Docs](https://gbdev.io/pandocs/) 是 Game Boy 技术文档的事实标准，由社区持续校勘维护，遇到寄存器/时序问题优先查它。
3. **选一条工具链** —— 想写汇编就用 [RGBDS](https://rgbds.gbdev.io/)，想写 C 就用 [GBDK-2020](https://gbdk-2020.github.io/gbdk-2020/)，不想写代码就直接玩 [GB Studio](https://www.gbstudio.dev/)（可视化拖拽）。
4. **跟着入门教程走一遍** —— [gb-asm-tutorial](https://gbdev.io/gb-asm-tutorial)（RGBDS 汇编）是目前最系统的中英可读教程。
5. **边学边用模拟器调试** —— 调试推荐 [Emulicious](https://emulicious.net/)、[SameBoy](https://github.com/LIJI32/SameBoy) 或 [BGB](https://bgb.bircd.org/)，它们都自带断点、内存/VRAM 查看、调色板观察等开发者功能。
6. **想逆向已有游戏** —— 参考 [pret](https://github.com/pret) 组织下 Pokémon 系列的反汇编工程，这是社区质量最高的一批参考实现。

## 分类速查

下表给出原项目的每一个大分类，配上**中文说明**和**跳转链接**。点"链接"会跳到原项目对应章节。

### 🌐 社区 Community
社区聚集在 Discord 和 gbdev.gg8.se 论坛。中文圈目前相对分散，可以先加入英文 Discord 观察讨论。
→ [Community](https://github.com/gbdev/awesome-gbdev#community) · [gbdev 聊天入口](https://gbdev.io/chat.html)

### 📚 文档 Documentation
**必读**：Pan Docs（综合技术参考）、TCAGBD（精确到时钟周期的行为描述）、Gekkio 的 Complete Technical Reference（硬件细节）。另外按主题细分有：操作码（Opcodes）、GBC 专有特性、硬件原理图、外设（打印机、红外、条码、摄像头等）、卡带类型（MBC1/2/3/5 等）。
→ [Documentation](https://github.com/gbdev/awesome-gbdev#documentation)

### 🎮 模拟器开发 Emulator Development
想自己写模拟器的话，这里收录了十几篇"造轮子"教程和经验贴（Rust/Go/JS/WASM 各种语言都有），以及社区公认的一套**测试 ROM 套件**（Blargg、Mooneye、SameSuite、Mealybug Tearoom、dmg-acid2 / cgb-acid2），通过这些测试才算"准确的模拟器"。
→ [Emulator Development](https://github.com/gbdev/awesome-gbdev#emulator-development) · 开源模拟器整表见 [EMULATORS.md](./EMULATORS.md)（中文版说明）

### 🛠 软件开发工具 Software Development
- **汇编器 Assemblers**：RGBDS（事实标准）、ASMotor、wla-dx。
- **编译器 Compilers**：GBDK-2020（C，最成熟）；此外有 Wiz、gbforth、Rust-GB、gbdk-go 等实验性方案。
- **模拟器 Emulators**：开发常用的有 BGB、SameBoy、Emulicious、mGBA、Mooneye GB 等。
- **工具 Tools**：引擎（ZGB、Retr0 GB）、图形转换（GBTD/GBMB、png2gb、Tilemap Studio、SuperFamiconv）、硬件工具（卡带 dumper、打印机嗅探）、音乐驱动（hUGETracker、GBT Player、GBSoundSystem、CBT-FX 等）。
→ [Software Development](https://github.com/gbdev/awesome-gbdev#software-development)

### 💻 编程指南 Programming
按语言分两块：
- **汇编 (ASM)**：[gb-asm-tutorial](https://gbdev.io/gb-asm-tutorial) 是入门首选；此外有 `hardware.inc`（寄存器定义）、各种 boilerplate 模板、VSCode/Vim/Sublime 的语法高亮包。
- **C 语言**：围绕 GBDK 的一系列教程，含精灵动画、调色板、手柄输入等专题。
→ [Programming](https://github.com/gbdev/awesome-gbdev#programming)

### 🕹 开源 Homebrew
完整开源的 Game Boy 游戏，分 ASM 实现、C 实现、GB Studio 作品、Demo 作品四类，共数十个项目。在线试玩可去 [Homebrew Hub](https://hh.gbdev.io)。
→ [Homebrews](https://github.com/gbdev/awesome-gbdev#homebrews)

### 🔍 逆向工程 Reverse Engineering
包括从零拆解 ROM 的教程（radare2 实战、DMA 劫持技巧），以及社区拆解完成的经典游戏反汇编工程：宝可梦红/蓝/黄/水晶/金银/弹珠台/卡牌/太空世界 Demo、塞尔达传说 梦见岛 DX、时空之章、俄罗斯方块、最终幻想外传、牧场物语 3 等。
→ [Reverse Engineering](https://github.com/gbdev/awesome-gbdev#reverse-engineering)

### 📷 Game Boy Camera
这部分很有趣——Game Boy Camera 是 1998 年的数码相机外设，社区搞出了：用 Arduino/ESP8266 伪装打印机抓图、给镜头加 Canon EF 卡口、Web 端照片画廊、模拟打印纸张效果等玩法。
→ [Game Boy Camera](https://github.com/gbdev/awesome-gbdev#game-boy-camera)

### 🔗 相关项目 Related Projects
杂项："FPGA 版 Game Boy"（papiGB、VerilogBoy）、Brainf*ck 解释器、GB 作曲工具（ArduinoBoy、mGB、LSDj 配套工具）、卡带读写器（GBxCart-RW、GBCartRead）、自制操作系统（gbos）、Super Game Boy 破解等。
→ [Related Projects](https://github.com/gbdev/awesome-gbdev#related-projects)

### 📇 卡带清单
原项目附带的完整卡带数据表见 [CartridgeList.csv](./CartridgeList.csv)（原样保留，未翻译），记录了所有正式发售游戏的卡带类型、ROM/RAM 容量等硬件信息。

## 本仓库内容

- [README.md](./README.md) — 本文件，中文导读正文。
- [EMULATORS.md](./EMULATORS.md) — 开源模拟器列表的中文分类说明（不复制原表，改为按语言和用途引导）。
- [MORE.md](./MORE.md) — "补充资源"区的中文说明。
- [CONTRIBUTING.md](./CONTRIBUTING.md) — 如何参与本中文导读的贡献指南。
- [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md) — 行为准则中文版。
- [CartridgeList.csv](./CartridgeList.csv) — 原项目卡带数据表，未改动。
- [LICENSE](./LICENSE) — 沿用原项目的 GPLv3 授权文本。

## 如何参与贡献

欢迎补充中文上下文、修正术语、添加新手指引。提 PR 前请先看 [CONTRIBUTING.md](./CONTRIBUTING.md)。
如果你想补充的是**资源链接本身**，更推荐直接向上游 [gbdev/awesome-gbdev](https://github.com/gbdev/awesome-gbdev) 提交 PR，让全球开发者都能受益。

## 授权与署名

- **原项目**：[gbdev/awesome-gbdev](https://github.com/gbdev/awesome-gbdev)
- **原作者 / 维护方**：[@avivace](https://github.com/avivace) 与 [gbdev 社区](https://github.com/gbdev)
- **原项目授权**：GPLv3
- **本项目性质**：非官方中文导读 / 索引（Unofficial Chinese companion guide）
- **本项目授权**：沿用 GPLv3，见 [LICENSE](./LICENSE)

如果原项目维护者希望本仓库做任何调整（包括更名、下架、合并到官方），请通过 Issue 联系。

## 致谢

感谢 [@avivace](https://github.com/avivace) 和 gbdev 社区多年来对 Game Boy 开发生态的整理、维护与推广，让这份列表成为全球复古游戏开发者绕不开的入口。本中文导读仅是希望让更多中文读者也能找到这扇门。
