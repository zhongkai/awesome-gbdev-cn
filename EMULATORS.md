# 开源 Game Boy 模拟器速查（中文版）

> 对应原项目：[gbdev/awesome-gbdev · EMULATORS.md](https://github.com/gbdev/awesome-gbdev/blob/master/EMULATORS.md)
>
> 本文不复制原始表格，而是**按语言和用途**把原表中的 50+ 个开源模拟器重新组织一遍，方便中文读者按照"想玩"、"想学习实现"、"想做模拟器底座"三种动机快速定位。具体仓库链接请点回原始表格。

---

## 日常使用推荐

如果你只是想找一个"平时用得顺手"的开源模拟器，不用关心源码：

- **SameBoy**（C）— 精度高、自带调试器，macOS / Windows / Linux。
- **mGBA**（C）— 其实是 GBA 模拟器，顺带兼容 GB/GBC，跨平台最稳。
- **Gearboy**（C++）— 支持 iOS / Raspberry Pi / Mac / Windows / Linux。
- **Gandalf**（C++，SDL/ImGui）— 现代 UI，内置可视化调试器。
- **vaporBoy**（JavaScript，PWA）— 浏览器里即开即用，底层是 wasmBoy。
- **Boytacean**（Rust + WASM）— 网页端体验不错。

调试/开发向建议优先 SameBoy、Emulicious、BGB（这三个在原 README 里也被反复推荐）。

## 想"造轮子"学习 —— 按语言选起点

读别人的模拟器源码是学习 Game Boy 硬件的最佳途径之一。下面按语言分组，挑了每种语言里最值得读的几个。

### C / C++

- **Binjgb** — 约 5000 行 C，能通过大部分测试 ROM，支持倒放，可编译成 WASM 跑在浏览器里。**新手强烈推荐先读这一个**。
- **SameBoy** — 精度派代表，长期跟进最新测试 ROM。
- **Peanut-GB** — 单头文件 C99 库，牺牲精度换性能，适合嵌入到其他项目里。
- **giibiiadvance** — 少见地实现了 Game Boy Camera。
- **gnuboy** — ANSI C，经典老项目。
- **PatBoy** / **GameLad** / **GBE+** — C++ + SDL，均带可视化调试。

### Rust

- **gb-rs** / **rustboy** / **scimitar** — 偏教学。
- **Boytacean** — 带 WASM 前端，工程相对完整。
- **MagenBoy** — 支持裸机 Raspberry Pi 运行，硬件玩家会喜欢。
- **barnacleboy** — 小巧。
- **Gameboy (raphamorim)** — 桌面端 + WASM 浏览器端一套。

### Go

- **goboy** — 文档和代码风格都比较干净，适合 Go 开发者入门。
- **gomeboycolor** — 跨平台，有 WASM 版本，自带教程站点。
- **Worldwide** — 日文注释为主，GBC 功能完整。
- **gameboyGO** — 早期实现。

### Java / Kotlin

- **Coffee GB** — Java 8，代码组织清晰，社区推荐。
- **OOPBoy** — Java，调试功能丰富。
- **Kotlin-Gameboy-Emulator** / **xgbc** — Kotlin。
- **AndroidGameBoyEmulator** — Android 专用。

### C# / .NET

- **Emux** — C#。
- **Y2Dmg** — 通过 Blargg 测试集，核心跨平台（.NET Core）。
- **Castor** — C# + MonoGame。

### JavaScript / WebAssembly

- **wasmBoy** — AssemblyScript 写成的 WASM 库，配套 Preact 调试 Shell。
- **gameboy-Online** — 纯 HTML5 + JS。
- **node-gameboy** — Node.js。
- **GBRE** — iOS Safari / Chrome 专门适配。
- **weplay** — 多人协作玩同一个 Game Boy（趣味向）。

### 更小众的语言

- **elmBoy**（Elm）
- **DDMG**（D）
- **FunGBC**（F#）
- **Gambattye**（Swift，macOS，Gambatte 分支）
- **php-terminal-gameboy-emulator**（PHP 终端）
- **PyBoy**（Python，跨平台，有脚本 API，适合做 AI/自动化实验）
- **UEFIBoy**（UEFI，纯为了好玩）

## 作为"底座"嵌进自己项目

如果你要做的是模拟器之上的**二次开发**（比如 AI 训练、TAS 工具、可视化分析），推荐关注：

- **gameboycore**（C++11，零依赖后端库）
- **Peanut-GB**（C99 单头文件）
- **wasmBoy**（WebAssembly 库形态）
- **PyBoy**（Python 脚本 API，社区已有做强化学习 agent 的先例）

## 掌机 / 奇特平台移植

- **GameYob** — Nintendo DS/3DS。
- **PlutoBoy** — 甚至支持 Sony PSP。
- **MagenBoy** — 裸机 Raspberry Pi。
- **SmartGear** — 针对低性能设备的优化版本。

## 测试 ROM（判断模拟器"准不准"）

原 README 在 Emulator Development 分类里列了社区公认的四套测试 ROM：

- **Blargg** — 经典的 CPU/音频/时序测试。
- **Mooneye Test Suite** — Gekkio 出品，精度派金标准。
- **SameSuite** — 跟 SameBoy 一起维护的测试。
- **Mealybug Tearoom Tests** — 专攻 PPU 像素时序的回归测试。
- **dmg-acid2 / cgb-acid2** — 单帧图像对比，看 PPU 渲染是否正确。

如果你在写自己的模拟器，把这几套跑起来能快速暴露问题。

---

完整的英文表格（带每个项目的原始描述）仍以上游为准：
[gbdev/awesome-gbdev · EMULATORS.md](https://github.com/gbdev/awesome-gbdev/blob/master/EMULATORS.md)。
