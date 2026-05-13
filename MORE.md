# 补充资源（中文说明）

> 对应原项目：[gbdev/awesome-gbdev · MORE.md](https://github.com/gbdev/awesome-gbdev/blob/master/MORE.md)
>
> 本文件对原 **MORE.md** 里的条目做中文说明。原项目约定：**未完成、非英文、或者没有达到 "awesome" 主列表质量标准，但与 Game Boy 开发仍然相关**的资源，会被放到 MORE 里。所以这里的东西不代表"不好"，只是"需要自己判断取舍"。

完整英文原表见：[MORE.md](https://github.com/gbdev/awesome-gbdev/blob/master/MORE.md)。下文保留原链接，方便直接点开。

---

## 杂项教程与经验

- [gameboy homebrew](https://github.com/ProudGecko/gameboy) — David Schamber 的 Homebrew 开发笔记。
- [How to make a (GameBoy) emulator?](https://github.com/gb-archive/salvage/blob/master/misc/Petar-V-emulation.pdf) — 剑桥大学 Petar Veličković 的 PDF，讲模拟器实现思路。
- [New Down and Dirty Gameboy VRAM Timing Document + Test ROM](http://forums.nesdev.com/viewtopic.php?t=7861) — Kevtris 整理的 VRAM 时序笔记 + 测试 ROM，NESDev 论坛帖。
- [Open Game Boy Documentation Project](https://mgba-emu.github.io/gbdoc/) — mGBA 团队维护的文档重写项目，目标是在 Pan Docs 基础上修正错误、整理成单页。进度：WIP（持续更新中）。
- [Game Boy CPU Manual](http://marc.rawer.de/Gameboy/Docs/GBCPUman.pdf) — 汇编指令/时序/操作码老 PDF。**注意：内含已知错误**，当速查可以，权威仍以 Pan Docs 为准。
- [GBDK tutorials in french](https://blog.flozz.fr/2018/10/01/developpement-gameboy-1-hello-world/) — 法语 GBDK 教程系列。懂法语的同学可以试试，不懂也可以看代码。

## 工具

- [GBZ80 to items](http://issotm.github.io/gbz80toitems3/) — 在线转换器，把 Game Boy 汇编指令映射为宝可梦红/蓝/黄里"道具序列"的玩法，用于**道具利用（Arbitrary Code Execution）**TAS。源码：[ISSOtm/gbz80-to-items](https://github.com/ISSOtm/gbz80-to-items)。

## 软件开发工具

- [Asm83](https://github.com/inufuto/asm8) — 针对复古 CPU（含 Game Boy 的 sm83）的汇编器 + 链接器 + 库管理器。
- [Cate83](https://github.com/inufuto/Cate) — 为 sm83 写的"类 C"语言编译器。
  - 示例项目：[Cate_examples/megaduck](https://github.com/inufuto/Cate_examples/tree/main/megaduck)，目标平台是 **MegaDuck**（Game Boy 克隆机）。

## 文档 / 老资料

以下三份属于历史文档，内容年代较早，看新手教程受挫时可以翻来对照硬件细节，**不建议当主教材**：

- [GB ASM Tips](https://raw.githubusercontent.com/gb-archive/salvage/master/txt-files/gb-asm-tips.txt) — Jeff Frohwein 的汇编小技巧合集。
- [GB Instructions](https://raw.githubusercontent.com/gb-archive/salvage/master/txt-files/gb-instructions.txt) — Game Boy 汇编指令表。
- [GB Technical Information](http://fms.komkon.org/GameBoy/Tech/) — 一些很老但仍被引用的代码/硬件资料。

## 速查小抄（Cheatsheets）

打印出来贴在显示器旁边很方便：

- [devrs.com/gb/files/opcodes.html](http://www.devrs.com/gb/files/opcodes.html) — 操作码网页版。
- [GBZ80 Opcodes PDF](http://goldencrystal.free.fr/GBZ80Opcodes.pdf) — PDF 版操作码卡片。
- [GBCribSheet000129.pdf](https://github.com/gb-archive/salvage/blob/master/misc/GBCribSheet000129.pdf) — Justin Lloyd 的 [Gameboy-Cribsheet](https://github.com/JustinLloyd/Gameboy-Cribsheet)，老牌速查表。
