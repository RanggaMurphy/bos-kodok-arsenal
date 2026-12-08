---
name: ctf-reverse
description: |
  CTF 逆向工程专项：理解编译/混淆/加壳/虚拟化目标的工作原理，提取 flag/key/password。
  覆盖范围：crackme、binary bomb、key validator、混淆代码、算法还原、自定义 VM、APK/WASM/固件反编译、反调试绕过、Python/Rust/Go/Java 等语言二进制。
  触发关键词：reverse、逆向、crackme、反编译、decompile、obfuscation、混淆、anti-debug、angr、Ghidra、IDA、radare2、Frida、Unicorn、Qiling、custom VM、字节码、壳、packed、APK、WASM、固件。
  不适用：漏洞已理解只需写 exploit（用 ctf-pwn）、纯取证、纯密码学、纯 Web。
license: MIT
compatibility: Requires filesystem-based agent (Claude Code or similar) with bash, Python 3, and internet access for tool installation.
allowed-tools: Bash Read Write Edit Glob Grep Task WebFetch WebSearch
metadata:
  user-invocable: "false"
---

# CTF Reverse Engineering（逆向工程）

> 融合自 ljagiello/ctf-skills（技术广度）、cyberkaida/reverse-engineering-assistant（概念框架）、zhaoxuya520/reverse-skill（工程化流程）。仅限 CTF / 授权分析。

## 一、核心思维框架

每道逆向题，先回答三个问题：

### Q1: 程序期望什么输入？
- 输入格式：字符串 / 数字 / 二进制数据？
- 输入结构：长度、编码、格式约束？
- 校验标准：检查、比较、约束？

### Q2: 程序做了什么？
- 变换：加密、哈希、编码、计算？
- 比较：对比硬编码值 / 派生值？
- 算法：标准密码学 / 自定义逻辑 / 数学？

### Q3: 如何逆向得到答案？
- 操作可逆吗？（加密 vs 哈希）
- 能爆破吗？（密钥空间、性能）
- 能推导吗？（解方程、回溯）
- 能绕过吗？（patch、调试、操纵状态）

**关键原则：不需要理解全部，只需要找到通往 flag 的最短路径。**

## 二、工程化工作流

```
Triage（5 分钟）
├─ strings / file / checksec
├─ 运行一下看行为
├─ 快速判断难度和类型
└─ → 决定走哪条路

Static Analysis
├─ Ghidra / IDA / radare2 反编译
├─ 找 main → 找校验逻辑
├─ 识别算法（XOR/RC4/AES/自定义）
└─ → 判断是否需要动态

Dynamic Analysis
├─ GDB 断点 / Frida hook
├─ ltrace / strace
├─ angr 符号执行
├─ Unicorn / Qiling 模拟
└─ → 提取密钥或绕过校验

Synthesis
├─ 写 solver 脚本
├─ 验证 flag
└─ → 产出 flag
```

## 三、Quick Wins（先试这些！）

很多简单题 30 秒就能出 flag：

```bash
# 明文字符串
strings binary | grep -inE "flag|ctf\{|congrat|correct|wrong"
rabin2 -z binary | grep -i "flag"

# 动态分析（经常直接出 flag）
ltrace ./binary
strace -f -s 500 ./binary

# 运行测试输入
./binary AAAA
echo "test" | ./binary
```

## 四、工具安装

```bash
# Python
pip install frida-tools angr qiling uncompyle6 capstone lief z3-solver unicorn keystone-engine

# Linux 系统
apt install gdb radare2 binutils strace ltrace apktool upx

# radare2 插件
r2pm -ci r2ghidra   # radare2 内置 Ghidra 反编译器

# 手动
# pwndbg: git clone https://github.com/pwndbg/pwndbg && ./setup.sh
# Ghidra: https://ghidra-sre.org/
# IDA: https://hex-rays.com/
```

## 五、技术文档索引

### 工具链
- [tools.md](tools.md) — 静态分析工具总览：GDB/Ghidra/radare2/IDA/Binary Ninja/dogbolt.org/RISC-V/Unicorn/Python 字节码/WASM/APK/.NET/加壳
- [tools-dynamic.md](tools-dynamic.md) — 动态分析：Frida（hook、反调试绕过、内存扫描、Android/iOS）、angr 符号执行、lldb、x64dbg
- [tools-emulation.md](tools-emulation.md) — 模拟框架：Qiling（跨平台 OS 级模拟）、Triton（DSE）、Intel Pin 指令计数 + 遗传算法侧信道、LD_PRELOAD 时间冻结
- [tools-advanced.md](tools-advanced.md) — 高级工具 Part 1：VMProtect/Themida 分析、BinDiff/Diaphora 二进制 diff、D-810/GOOMBA/Miasm 去混淆、Manticore、Rizin/Cutter、RetDec、VM 字节码 lifting
- [tools-advanced-2.md](tools-advanced-2.md) — 高级工具 Part 2：GDB Python 脚本、条件断点/观察点、rr 反向调试、Ghidra 脚本、Binary Ninja API patch、LD_PRELOAD execute-only dump
- [tools-mcp.md](tools-mcp.md) — MCP 集成：IDA Pro MCP、Ghidra MCP（headless）、JADX MCP、JNI 边界 dlopen
- [radare2-r2pipe.md](radare2-r2pipe.md) — radare2 脚本深度：batch 模式、r2ghidra、ESIL 模拟、r2pipe JSON
- [unicorn-emulation.md](unicorn-emulation.md) — Unicorn CPU 模拟：ARM/MIPS/Thumb、混合模式、固件 MMIO、Keystone+Capstone trace、自定义 VM

### 模式识别
- [patterns.md](patterns.md) — 基础模式：自定义 VM、反调试、nanomites、自修改代码、XOR、S-box、SECCOMP/BPF、异常处理、字节变换
- [patterns-runtime.md](patterns-runtime.md) — 运行时 patch 与 oracle 技术：多阶段 shellcode、时序侧信道、多线程反调试、信号 handler chain
- [patterns-ctf.md](patterns-ctf.md) — CTF 模式 Part 1：隐藏 VM opcode、LD_PRELOAD 密钥提取、SPN 提取、GBA meet-in-the-middle、内核模块迷宫
- [patterns-ctf-2.md](patterns-ctf-2.md) — CTF 模式 Part 2：多层自解密爆破、栈字符串解密、前缀哈希爆破、CVP/LLL 格、决策树混淆、GF(2^8) 高斯消元
- [patterns-ctf-3.md](patterns-ctf-3.md) — CTF 模式 Part 3：Z3 单行电路、键盘 LED Morse、C++ 析构隐藏、GLSL shader VM、TensorFlow DNN 反演、BPF JIT 分析

### 语言识别
- [languages.md](languages.md) — Python 字节码 & opcode 重映射、Pyarmor 脱壳、Unity IL2CPP、HarmonyOS HAP/ABC、Brainfuck/esolang、UEFI、OPAL
- [languages-platforms.md](languages-platforms.md) — Roblox、Godot、Rust serde_json、Android JNI/DEX、Verilog、Electron ASAR、Node.js
- [languages-compiled.md](languages-compiled.md) — Go（GoReSym/goroutine/channel）、Rust（demangle/Option/Vec）、Swift（protocol witness）、Kotlin/JVM 协程、Haskell GHC CMM、C++（vtable/RTTI/STL）

### 平台
- [platforms.md](platforms.md) — macOS/iOS（Mach-O/代码签名/ObjC runtime/Swift/dyld）、嵌入式固件（binwalk/UART/JTAG/SPI/ARM/MIPS/RTOS）、内核驱动（.ko/eBPF/.sys）、游戏引擎（Unreal/Unity/Lua）、汽车 CAN
- [platforms-hardware.md](platforms-hardware.md) — HD44780 LCD GPIO 重建、RISC-V 高级、ARM64/AArch64 逆向与利用

### 反分析
- [anti-analysis.md](anti-analysis.md) — 反分析分类：Linux 反调试（ptrace/proc/timing/signals）、Windows 反调试（PEB/NtQuery/heap/TLS/断点检测）、反 VM/沙箱（CPUID/MAC/timing）、反 DBI（Frida 检测）、代码完整性/自哈希、反汇编对抗、MBA 识别与简化
- [anti-analysis-ctf.md](anti-analysis-ctf.md) — CTF 实战：SIGILL 切换执行模式、SIGFPE 侧信道、trace inversion、无调用函数链、process_vm_writev dump

### 辅助
- [mba-simplification.md](mba-simplification.md) — MBA 简化：msynth oracle-backed Simplifier、Miasm 集成
- [field-notes.md](field-notes.md) — 速查笔记：二进制类型、反调试绕过、CTF 案例

## 六、逆向通用技巧

### 比较方向（关键！）
两种模式：
1. `transform(flag) == stored_target` — 逆变换
2. `transform(stored_target) == flag` — flag 就是变换后的数据，直接对存储值做变换

### 内存 Dump 策略
**核心思想：让程序自己算出答案，然后 dump 出来。**
在最终比较处断下（`b *main+OFFSET`），输入任意正确长度的数据，然后 `x/s $rsi` 看计算出的 flag。

### PIE 调试
```bash
gdb ./binary
start                    # 解析 PIE 基址
b *main+0xca             # 相对 main 的偏移
run
```

### 常见加密模式
- 单字节 XOR — 爆破 256 个值
- 已知明文 XOR（`flag{`、`CTF{`）
- RC4 + 硬编码密钥
- 自定义置换 + XOR
- 位置索引 XOR（`^ i` 或 `^ (i & 0xff)`）+ 循环密钥

### 工具速查
```bash
# Radare2
r2 -d ./binary
aaa                # 分析
afl                # 函数列表
pdf @ main         # 反汇编 main
pdg                # r2ghidra 反编译

# Ghidra headless
analyzeHeadless project/ tmp -import binary -postScript script.py

# IDA
ida64 binary
```

## 七、任务完成自检

- [ ] 我是否做了 Triage（strings/file/checksec）？
- [ ] 我是否尝试了 Quick Wins（ltrace/strace/Frida hook strcmp）？
- [ ] 我是否用反编译器看了校验逻辑？
- [ ] 我是否识别了算法类型（标准 vs 自定义）？
- [ ] 我是否产出了 solver 脚本并验证了 flag？

## 何时切换到其他 skill

- 漏洞已理解，需要写 exploit → `ctf-pwn`
- 取证类（磁盘/PCAP/内存）→ `ctf-forensics`
- 纯密码学问题 → `ctf-crypto`
- Web 应用 → `ctf-web`
- 恶意软件（C2/加壳/逃逸）→ `ctf-malware`

## 使用声明

本技能仅用于 CTF 竞赛、授权分析。请勿对未授权目标使用。
