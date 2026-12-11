---
title: "WebAssembly from the Ground Up — 从手写字节码到小型编译器"
date: 2026-12-11
tags: [resource, webassembly, compiler, bytecode, javascript, reference]
---

## 一句话总结

15 章免费在线书，用 JavaScript 从手写 Wasm 二进制模块开始，一路构建出能把玩具语言 Wafer 编译成 WebAssembly 1.0 的小型编译器，途中补上 LEB128 编码与安全模型两块硬骨头。

## 为什么关注

它的入口是手写字节码，不是用工具链。第 1 章就用 JavaScript 拼出一个最小的合法 module——magic number、version，以及 type、function、code 三个 section 各自的长度前缀（长度本身用 LEB128 编码），然后 `node --test` 验证字节没写错。绝大多数 Wasm 材料从 wasm-pack 或 Emscripten 开始，学到的是「怎么编译过去」，而 module 里究竟有什么始终是黑箱。这本书反过来，先让你把 module 一个字节一个字节造出来，再谈编译。

LEB128 单独开了一章 deep dive，因为它是 Wasm 里最反直觉的细节：section 长度、i32 常量、函数索引全部使用变长编码，同一个数值占几个字节取决于数值本身。不掌握它，读任何 .wasm 的 hexdump 都是天书；掌握它之后，一个模块的结构在十六进制里就是可读的。

安全模型也独立成章。Wasm 相对 ActiveX、Native Client、asm.js 的根本差异不在性能，而在「验证成本低到可以在加载时做完」——控制流完整性、线性内存的边界检查、没有间接跳转，这几条加在一起才让不可信模块能和其他代码共享同一地址空间。这一章是全书唯一从设计动机讲为什么这么定规矩的地方。

代码是 MIT 许可，每个 milestone 都有完整源码和测试，可以跳章、可以对照自己写到哪一步出了偏差。三个 deep dive（变长整数编码、安全模型、调试符号）可以脱离主线单独读，适合已经有 Wasm 使用经验但缺底层模型的人。

稀缺性在于：Core Spec 是规范语言，本身不是学习材料；市面材料多数停在「怎么用」，深入到 module 二进制格式的很少，中文材料里几乎没有。作者之一是 Ohm 解析工具包的主要维护者，解析那部分直接交给 Ohm，注意力全部留在 Wasm 上。

## 何时不必读

- 目标只是把已有的 Rust 或 C++ 项目跑进浏览器——wasm-pack 或 Emscripten 就够，字节层是过度投资
- 不打算写编译器、runtime 或 Wasm 工具链——手写字节码学完没有落点
- 想了解 GC、component model、WASI 2.0 等新提案——本书以 Wasm 1.0 为主，这些不在范围内
- 代码全部是 JavaScript，需要中等以上水平；不存在 Rust 实现版本

## 来源

[wasmgroundup.com](https://wasmgroundup.com/)
