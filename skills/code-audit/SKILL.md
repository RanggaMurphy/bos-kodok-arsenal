---
name: "code-audit"
description: "代码审计与漏洞挖掘方法论：十维攻击面模型、假设驱动挖掘、危害评级、源码泄露检测。对源码做安全审计或逆向挖掘漏洞时加载。"
---

# 代码审计方法论（Code Audit）

融合 ymaine 的十维攻击面模型 + Claude-Red 的 vuln-classes/bug-identification + Prohao42 的假设驱动引擎。

## 十维攻击面模型（审计入口）
逐维度扫输入与数据流：
1. 用户输入入口（HTTP 参数、header、cookie、上传）。
2. 文件读写（路径拼接、include、上传回显）。
3. 数据库交互（SQL/NoSQL 拼接、ORM 危险用法）。
4. 命令执行点（`exec/system/popen`、模板引擎、反序列化）。
5. 认证授权（校验位置、可绕过、默认凭据）。
6. 会话与令牌（JWT、随机数、cookie 属性）。
7. 序列化点（serialize/unserialize/pickle/yaml）。
8. 外部交互（SSRF 点、第三方回调、URL 拼装）。
9. 竞态与并发（共享状态、TOCTOU、文件锁）。
10. 配置与部署（暴露接口、调试开关、密钥硬编码）。

## 现象 / 漏洞验证分界
- 先找**现象**（危险 sink、危险 API），再验证是否**可到达**与**可控**（数据流从输入贯通到 sink）。
- 未验证/不可达的只标"嫌疑"，写进候选清单而非成果。
- 版本命中 CVE 也只是线索，须证明代码路径实际被调用。

## 假设驱动挖掘循环
1. 嗅探/扫描生成候选（静态 grep + 污点追踪）。
2. 对每个候选提出可证伪假设（"该 sink 是否受不受信任输入控制？"）。
3. 用最小 PoC 验证（可控性、可达性、影响）。
4. 记录通过/失败，淘汰不可证者。
5. 交叉验证降低误报（多 payload、正反向对照）。

## 危害评级
- 按影响面（数据泄露 / 命令执行 / 认证绕过）+ 可被触发（是否需认证、需不需要交互）+ 严重等级三轴定级。

## 源码泄露检测
- `.git` / `.svn` / `.DS_Store` / 备份文件、source map、暴露的构建产物、`goop` git 泄露。

## 工具
- 静态：grep/semgrep/CodeQL（污点）、语言专用 AST。
- 动态：复用 `web-injection` / `web-architectural` 验证链。

## 产出物
`candidates/ · confirmed/ · (PoC、sink 路径、数据流图) · report-findings.md`；只把 confirmed 进最终报告。