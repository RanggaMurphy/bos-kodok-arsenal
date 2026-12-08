---
name: "web-architectural"
description: "Web 架构层攻击：路径穿越/LFI、文件上传、反序列化、原型污染、条件竞争、401/403 绕过、WAF 绕过、请求走私。面对架构性漏洞或绕过类任务加载。"
---

# Web 架构层攻击（Web Architectural）

综合 ymaine 的架构攻击面与 Claude-Red 的 web 高级类，WAF 对抗参考 Prohao42。

## 1. 路径穿越 / LFI
- 编码绕过（URL/双编码/超长 UTF-8 / null byte）。
- PHP wrapper 链：`php://filter` 读取、`data:` 等。
- LFI→RCE：日志投毒、session 文件、`/proc/self/environ`。

## 2. 文件上传
- 绕过：扩展名（黑名单双写/大小写）、MIME 伪造、魔数 polyglot、客户端校验绕过。
- 目标：webshell 部署 + 可访问路径定位。

## 3. 反序列化
- 语言覆盖 Java/PHP/Python/.NET/Ruby/YAML gadget 链。
- 典型：写文件→RCE、`php` phar 触发、`python pickle`。

## 4. 原型污染 / 类型混淆
- JSON 原型污染（`__proto__` / `constructor.prototype`）。
- 类型混淆：对 API 输入做类型转换（int/string/array/object）观察行为差异。

## 5. 条件竞争
- TOCTOU、券码复用、限流绕过、双重支付。
- 单包攻击、多线程并发触发。

## 6. 401/403 绕过
- 路径归一化、大小写、分号/扩展、`X-Forwarded-For` 伪造内网回源、`X-Original-URL`。

## 7. 请求走私
- CL.TE / TE.CL / HTTP/2 降级、TE 混淆；CL.0 检测与 10 个混淆变体。
- 与猎手配合做前端缓存投毒/认证绕过。

## 8. WAF 绕过
- **14 种 WAF 指纹**识别（宝塔、Cloudflare、阿里云等）。
- **编码链策略**：按 WAF 分派编码器（16+ 种：URL/十六进制 0x/unicode/注释 `/*!50000*/`/case 变换）。
- HTTP 协议层绕过（分块传输、换行差异）。

## 9. Open Redirect / HPP
- 协议相对、编码链、@ 技巧；参数污染（HPP）做 WAF 绕过/逻辑混淆。

## 原则
- 每个架构类同样走"负对照 + OOB/显式回显"验证，防误报。
- 武器化（写 webshell、反弹、链式 RCE）须结合 `web-injection` 与显式授权。

## 产出物
`lfi/ · upload/ · deser/ · race/ · bypass/ · smuggling/ · waf/`，按类型隔离，均含 PoC 与证据。