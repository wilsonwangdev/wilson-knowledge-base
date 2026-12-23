---
title: "Aurora Silicon — Apple Silicon 上的 Linux（与在做的 Windows）"
date: 2026-12-23
tags: [resource, linux, apple-silicon, asahi-linux, kernel, drivers, vulkan, reference]
---

## 一句话总结

为 Apple Silicon Mac 提供 Linux 的开源项目：自己适配内核与驱动（显示、GPU、Wi-Fi、音频、摄像头、Touch ID），打包成六个发行版的安装器，2026 年 12 月 22 日开放公开 beta（M1–M6 与 MacBook Neo）；同时在做让 Windows 直接跑在 Apple Silicon 上的驱动。整个项目建立在 Asahi Linux 的工作之上。

## 为什么关注

**它是「一条内核 + 多种发行版」，把发行版选择从硬件兼容性里解耦出来。** Omarchy（Hyprland，官方旗舰，与 Omarchy 团队合作）、Fedora、Arch Linux ARM、Debian、NixOS（各自 GNOME / KDE Plasma / 最小安装），再加一个 Ubuntu 系版本。它们的硬件支持完全一样，因为共用同一个 aurora 内核 —— 在 Asahi 时代选桌面往往等于选兼容性，这里不再是。

**图形与媒体栈是自研的，而且不是「能点亮屏幕」级别。** 自己的 Vulkan 1.4 与 OpenGL 4.6 驱动（通过 CTS，未认证），M3 及以后有硬件光线追踪与 mesh shading；x86 模拟走硬件 TSO 与 Apple 的 APFLG 扩展（FEX），所以 Steam / Proton 的 Windows 游戏不需要虚拟机；媒体栈含 H.264 / HEVC / VP9 / AV1 硬解（芯片支持的才有）与 ProRes 硬件编码。

**设备支持板是可核验的，这一点比「支持 M1–M6」那句宣传有用得多。** 每个机型 × 每个功能都标 working / partial / untested，并且附一条实测记录：内核版本、commit hash、跑过的检查。以 MacBook Neo（A18 Pro，代号 j700）为例：installer tested，31 working / 3 partial；音箱那条写着 100% 扫频 −24.89 / −24.24 dBFS、THD 0.54 / 0.95%、0 个 full-scale 采样。装之前就能知道你这台机器哪一项不通，而不是装完才发现。

**迁移和并存的成本都压到最低。** 装完与 macOS 并存，要求 macOS 27.2 或更高；已经在用 Asahi 的不必重装，一条命令切过来。Touch ID 与 Secure Enclave 在 Linux 下可用，并且与 macOS 同步生效；深度睡眠在多数机型上已实现（MacBook Neo 合盖约 0.05 W，约为此前功耗的 1/28）。

稀缺性在于门槛：Apple 不公开这些硬件的文档，能把这个层次的 bring-up 做出来的团队极少。Asahi 之后第二个，且把发行版、桌面、设备支持板三件事都做开了。

## 何时不必读

- 只是想把 Linux 装上自己的那台 Mac —— 直接看 `/docs/` 与 `/devices/`，这个站真正的价值在博客里
- 你的机型不在设备支持板上，或者标着 partial 的功能正是你要用的 —— beta 期大概率没戏
- 需要稳定环境 —— 官方原话就是「expect bugs, quirks, the occasional regression, and in rare cases a Mac that has trouble starting Linux」
- 场景不是 Apple Silicon 裸机（服务器、x86、或想在 macOS 里跑虚拟化）—— 这是另一类问题

## 来源

[Aurora Silicon](https://aurorasilicon.org/)
[设备支持板](https://aurorasilicon.org/devices/)
[文档](https://aurorasilicon.org/docs/)
[The Aurora Beta is here](https://aurorasilicon.org/blog/aurora-beta/)
