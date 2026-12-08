---
name: ctf-pwn
description: |
  CTF 二进制漏洞利用（Pwn）专项技能：栈溢出、格式化字符串、堆利用（House of Apple/Einherjar/Orange/Spirit/Lore/Force、tcache、fastbin、unsorted bin、FSOP）、ROP/ret2libc/SROP、内核 pwn、seccomp bypass、沙箱逃逸。
  触发场景：CTF pwn 题、二进制内存破坏漏洞利用、已识别漏洞点需构造 RCE、pwnable.kr/pwnable.tw/HackTheBox pwn 挑战。
  触发关键词：pwn、栈溢出、堆溢出、ROP、ret2libc、ret2csu、one_gadget、libc-database、堆利用、tcache、fastbin、unsorted bin、House of、FSOP、UAF、double free、kernel pwn、kROP、SMEP、SMAP、KASLR、modprobe_path、pwntools、GEF、pwndbg、checksec。
  不适用：逆向分析（应先 reverse engineering）、纯 Web/Crypto/Misc 题。
license: MIT
compatibility: Requires filesystem-based agent (Claude Code or similar) with bash, Python 3, and internet access for tool installation.
allowed-tools: Bash Read Write Edit Glob Grep Task WebFetch WebSearch
metadata:
  user-invocable: "false"
---

# CTF Binary Exploitation (Pwn)

> 融合自 ljagiello/ctf-skills（技术广度）、zhaoxuya520/reverse-skill（工程化流程）、cyberkaida/reverse-engineering-assistant（思维框架）。仅限 CTF / 授权靶场使用。

## 一、利用思维框架（先想再写）

每道 pwn 题，按三层递进思考：

### Layer 1: 数据流层 —— 攻击者可控数据去哪了？
- **输入源**：stdin、网络、文件、环境变量、命令行参数
- **目的地**：栈缓冲区、堆分配、全局变量
- **变换**：解析、拷贝、格式化、解码

### Layer 2: 内存安全层 —— 程序做了什么假设？
- **边界假设**：固定大小数组、分配尺寸
- **类型假设**：整数类型、指针有效性、结构体布局
- **控制流完整性**：返回地址、函数指针、vtable

### Layer 3: 利用层 —— 如何打破信任边界？
- **内存写**：覆盖关键数据（返回地址、函数指针、hook）
- **内存读**：泄漏信息（地址、canary、指针值）
- **控制流劫持**：重定向执行到攻击者控制位置
- **逻辑操纵**：改变程序状态以跳过检查或触发非预期路径

### 核心问题序列（按顺序问自己）
1. 我控制什么数据？（多少？什么格式？有什么限制——可打印字符、空字节？）
2. 数据流向哪里？（栈/堆/全局？哪个结构体字段？）
3. 程序在哪一步假设了安全边界？（长度检查？空终止？权限检查？）
4. 我有什么原语？（任意读？任意写？偏移写？UAF？）
5. 目标是什么？（拿 shell？读 flag？提权？）
6. 有什么缓解措施？（NX/Canary/PIE/RELRO/ASLR/seccomp/Fortify）
7. 最短利用路径是什么？（不要炫技，能稳就稳）

## 二、保护机制 → 利用策略决策树

| 保护 | 状态 | 含义 | 策略 |
|------|------|------|------|
| PIE | 关 | GOT/PLT/函数地址固定 | 直接覆写 |
| RELRO | Partial | GOT 可写 | GOT overwrite（最简单） |
| RELRO | Full | GOT 只读 | 改 `__free_hook`/`__malloc_hook`(glibc<2.34) 或返回地址/FILE struct |
| NX | 开 | 栈/堆不可执行 | 用 ROP/ret2libc，不能上 shellcode |
| Canary | 有 | 栈溢出被检测 | 先 leak canary 或走堆 |
| ASLR | 开 | 地址随机 | 先 leak 一个 libc/heap/code 地址 |

**快速决策：**
- Partial RELRO + No PIE → **GOT overwrite**（地址固定，最简单）
- Full RELRO → `__free_hook` / `__malloc_hook`（glibc < 2.34）或 FILE struct / 返回地址
- 有 Canary → 优先堆攻击，或先 leak canary
- 有 NX → ROP / ret2libc / one_gadget
- seccomp 开 → 走 ORW（open/read/write）而非 system

## 三、工程化工作流（从漏洞点到远程稳定 shell）

```
Step 1: 确认漏洞类型 + 保护机制
   ├─ checksec ./vuln（NX/Canary/PIE/RELRO/Fortify）
   ├─ file ./vuln + readelf -d ./vuln
   └─ 漏洞分类：栈溢出 / 格式化字符串 / 堆(UAF/DF/OF) / 整数 / 竞态 / 内核

Step 2: 选择利用策略
   ├─ NX关+无ASLR → 直接 shellcode
   ├─ NX开+给libc → ret2libc / one_gadget
   ├─ NX开+不给libc → leak 后 libc-database 反查
   ├─ 堆 → 按 glibc 版本选技术（见 heap-techniques.md）
   └─ 内核 → commit_creds / modprobe_path / core_pattern

Step 3: 准备 libc + gadget
   ├─ libc-database: ./find puts 0x6f0
   ├─ ROPgadget --binary ./libc.so.6 --only "pop|ret"
   ├─ one_gadget ./libc.so.6
   └─ libc.address = leak_addr - libc.sym['puts']

Step 4: 写 pwntools 模板（本地 process）
   ├─ context.binary = ELF('./vuln')
   ├─ p = process('./vuln') 或 gdb.debug('./vuln','b *main+xx')
   └─ payload = cyclic(N) + p64(ret) + ...

Step 5: 本地打通
   ├─ attach + 看寄存器 + 调 offset
   └─ pwndbg/GEF: vmmap / heap / bins / telescope

Step 6: 远程稳定化（关键！）
   ├─ libc 偏移：用 leak 反查 libc-database，别拍脑袋
   ├─ 栈对齐：16-byte 不对齐 → movaps 崩 → 加一个 ret gadget
   ├─ 网络延迟：recvuntil 精确锚字符串，禁用 sleep
   ├─ 缓冲：sendlineafter 比 sendline 稳
   └─ 多次跑：while True 验证成功率 ≥ 95%
```

## 四、技术文档索引（按需读取）

### 基础
- [overflow-basics.md](overflow-basics.md) — 栈/全局溢出、ret2win、canary bypass、forking server 字节爆破、结构体指针覆写、有符号整数绕过、parser stack overflow
- [rop-and-shellcode.md](rop-and-shellcode.md) — ret2libc 双阶段、ret2csu、bad char XOR 绕过、exotic gadgets（BEXTR/XLAT/STOSB/PEXT）、stack pivot、DynELF
- [rop-advanced.md](rop-advanced.md) — double stack pivot to BSS、SROP（含 UTF-8 约束）、seccomp bypass、RETF x64→x32、.fini_array hijack、ret2vdso、x32 ABI syscall alias
- [format-string.md](format-string.md) — 格式化字符串：leak、GOT overwrite、blind pwn、filter bypass、canary leak、__free_hook、.fini_array loop 多阶段、__printf_chk bypass

### 堆利用（重点）
- [heap-techniques.md](heap-techniques.md) — **House of Apple 2**（含 setcontext SUID 变体）、House of Einherjar、House of Orange/Spirit/Lore/Force、heap grooming、custom allocators（nginx/talloc）、classic unlink、musl libc heap（meta pointer + atexit hijack）、tcache stashing unlink、unsafe unlink + top chunk consolidation
- [heap-techniques-2.md](heap-techniques-2.md) — CTF writeup 变体：UAF vtable、tcache strcpy null-byte overflow、adjacent-struct fn-pointer overflow、hidden-menu tcache poisoning、tcache double-free + fake _IO_FILE vtable stdout hijack、tcache-to-fastbin promotion、IS_MMAPED bit-flip unsorted bin leak、fastbin LSB-only heap pointer overwrite
- [heap-fsop.md](heap-fsop.md) — `_IO_FILE` 利用：fastbin stdout vtable two-stage hijack（PIE+Full RELRO）、_IO_buf_base null-byte stdin hijack、glibc 2.24+ vtable validation bypass、unsorted-bin attack on stdin _IO_buf_end、realloc(ptr,0) as free() UAF
- [safe-linking-deep.md](safe-linking-deep.md) — **safe-linking 深入**：glibc 2.32+ fd 异或保护绕过、heap base leak 5 种方法、partial overwrite 爆破、tcache stashing、完整利用模板
- [glibc-2.34-post-hook.md](glibc-2.34-post-hook.md) — **glibc 2.34+ 无 hook 利用路径**：FSOP（_IO_FILE vtable）、__call_tls_dtors、exit_handler（ef_cxa）、_IO_list_all 链、setcontext+SROP、实战决策树
- [custom-protocol-pwn.md](custom-protocol-pwn.md) — **自研协议服务端 pwn**（实战：ggml RPC / llama-hack）：CMD 帧逆向、伪造 `rpc_tensor` 实现任意读（自洽 `ne`/`nb` 绕过 `ggml_nbytes` 断言）、结构体 iface 函数指针泄漏 libggml、GOT 泄漏 libc、覆写 `context` 字段让 `free` 变 `system`、输出先于响应头的裸读技巧

### 高级利用
- [advanced-exploits.md](advanced-exploits.md) — VM signed comparison、BF JIT shellcode、type confusion、off-by-one index、ASAN shadow、ret2dlresolve、seccomp + FSOP bypass
- [advanced-exploits-2.md](advanced-exploits-2.md) — io_uring UAF、GC null-reference cascade、leakless libc via stdout FILE overwrite、TLS destructor hijack via `__call_tls_dtors`、XSS-to-binary pwn bridge
- [advanced-exploits-3.md](advanced-exploits-3.md) — JIT sandbox escape、DNS compression pointer overflow、ELF code signing bypass、CRC oracle arbitrary read、UTF-8 case conversion overflow
- [advanced-exploits-4.md](advanced-exploits-4.md) — Windows SEH overwrite + pushad VirtualAlloc ROP、IAT-relative resolution、CFG bypass via system()、ARM Thumb shellcode、single-bit-flip mprotect exploit
- [advanced-exploits-5.md](advanced-exploits-5.md) — Chip-8 emulator OOB、double-precision float canary repositioning、bloom filter OOB
- [advanced.md](advanced.md) — Seccomp、UAF、JIT、ret2dlresolve、kernel basics

### 内核 pwn
- [kernel.md](kernel.md) — 内核利用基础：QEMU debug、heap spray structures（tty_struct/poll_list/user_key_payload/seq_operations）、kernel stack overflow、canary leak、ret2usr、kernel ROP、modprobe_path、core_pattern
- [kernel-techniques.md](kernel-techniques.md) — tty_struct kROP（fake vtable + stack pivot）、userfaultfd race stabilization、SLUB freelist hardening、leak via kernel panic、cross-cache CPU-split attack、PTE overlap file write
- [kernel-bypass.md](kernel-bypass.md) — KASLR/FGKASLR bypass（__ksymtab）、KPTI bypass（swapgs trampoline、modprobe_path/core_pattern via ROP）、SMEP/SMAP bypass、initramfs/virtio-9p workflow

### 辅助
- [arm-aarch64-pwn.md](arm-aarch64-pwn.md) — **ARM/AArch64 pwn 专项**：调用约定、x30 覆盖、ret2libc 模板、AArch64 ROP、SROP、ARM32 shellcode、交叉编译调试、架构差异速查
- [pwntools-cheatsheet.md](pwntools-cheatsheet.md) — **pwntools 实战速查**：IO 操作、调试、打包解包、ROP 构造、ELF 操作、shellcode、fmtstr_payload、ret2libc 完整模板、远程稳定化、常见错误排查
- [sandbox-escape.md](sandbox-escape.md) — Custom VM、FUSE/CUSE、restricted shell、process_vm_readv、named pipe size bypass
- [attack-playbook.md](attack-playbook.md) — Linux userland 攻击 playbook：输入/权限边界侦察、leak 选择、原语排序
- [static-signals.md](static-signals.md) — 静态信号：libc 版本、seccomp policy、RELRO/PIE/canary/NX 证据
- [field-notes.md](field-notes.md) — 堆利用速查、有用命令
- [pwnable-tw/README.md](pwnable-tw/README.md) — **43 个 pwnable.tw writeup**（orw/start/calc/hacknote/babystack/tcache_tear/death_note/applestore/bookwriter 等）

### 脚本工具
- `scripts/fmtstr_payload_suite.py` — 格式化字符串 payload 生成
- `scripts/ret2libc_two_stage.py` — ret2libc 双阶段模板
- `scripts/seccomp_orw_generator.py` — seccomp ORW payload 生成
- `scripts/shellcraft_asm.py` — shellcode 辅助
- `scripts/srop_execve.py` — SROP execve 模板

## 五、工具安装

```bash
# Python
pip install "pwntools==4.15.0" "ROPgadget==7.7" "ropper==1.13.13"

# Linux 系统
apt install gdb binutils strace ltrace qemu-system-x86

# 可选跨架构
apt install qemu-user qemu-user-static gdb-multiarch

# Ruby
gem install one_gadget seccomp-tools

# 手动
# pwndbg: git clone https://github.com/pwndbg/pwndbg && ./setup.sh
# checksec: pwntools 自带（checksec --file=binary）
# libc-database: git clone https://github.com/niklasb/libc-database && ./get
```

## 六、远程稳定化清单（本地通≠远程通）

| 问题 | 现象 | 解决 |
|------|------|------|
| libc 版本错 | 本地通，远程 SIGSEGV in system | leak 后 libc-database 反查 |
| 栈对齐 | system 立刻段错误（movaps） | ROP 链加一个 `ret` gadget |
| 网络延迟 | recv 收到一半 | `recvuntil(b'锚字符串')`，禁 sleep |
| 缓冲 | sendline 后无反应 | 改 `sendlineafter` |
| ASLR 浮动 | 概率成功 | 看是否 byte-level brute（1/16 不算稳） |
| 堆喷时序 | 偶发失败 | 放大 spray 数量 + padding chunk 防合并 |

## 七、任务完成自检（声称完成前必须通过）

- [ ] 我是否执行了工作流每一步（而不只是阅读）？
- [ ] 我是否用 `checksec` 确认了所有保护机制？
- [ ] 我是否用 leak + libc-database 确认了 libc 版本（没给 libc 时）？
- [ ] 我是否在 **remote 模式**下连续跑 20 次验证稳定性 ≥ 95%？
- [ ] 我是否处理了栈对齐（64 位加 ret gadget）？
- [ ] 我是否产出了可复现的 exploit 脚本和执行证据？

## 使用声明

本技能仅用于 CTF 竞赛、授权靶场、自有资产评估。请勿对未授权目标使用。
