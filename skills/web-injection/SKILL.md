---
name: "web-injection"
description: "Web 注入攻击：SQL/NoSQL/XSS/SSRF/XXE/SSTI/命令注入的检测、绕过与利用。目标含 SQL 注入、跨站脚本、SSRF 等场景时按需加载。"
---

# Web 注入攻击（Web Injection）

理论基础综合 ymaine 与 Claude-Red 的 web 方法论，检测与武器化参考 Prohao42 的黑盒/盲注/外带通道做法，工具链参考 DouglasRao 的 web-exploitation。

## 通用原则（判定优先）
- 先确认**无害信号**：特殊回显 / 延时 / 外带回连（OOB），再谈完整利用。
- 每种注入至少有"无参对照"（负对照）排除网络抖动等误报。
- 一张漏洞类对应一个 SKILL 页规格：找点 → 验证 → 工具 → 报告。

## 1. SQL 注入
- **探测**：黑盒上下文探测（数字/字符串），单引号、报错、布尔。
- **盲注**：布尔盲注多采样+单对复验；时间盲注一定带**负对照**（零延时孪生 payload）拒绝抖动误报；优先按 DBMS 选 payload（MySQL/MsSQL/PostgreSQL/Oracle/SQLite）。
- **UNION**：ORDER BY 列数枚举 + 唯一标记回显点定位；无回显时走 `union_blind + IF()` 模板。
- **DBMS 识别**：错误指纹遍历 5 大 DBMS 家族（Msg NNN / Conversion failed / ERROR: line / ORA-）。
- **工具**：检测确认后才用 `sqlmap` 利用，禁止当首轮扫描器。
- **武器化**：库名/用户/版本回显提取，按 DBMS 分派 INFORMATION_SCHEMA / sys.tables / all_tables / sqlite_master 枚举表列数据。

## 2. NoSQL 注入
- MongoDB 操作符注入、`$regex` 盲注入（black-box），`$where` 盲注差分 + JS oracle 二分抽取字段值。
- `$regex` 灾难回溯（ReDoS 时间型）。

## 3. XSS
- 类型：反射/存储/DOM，**注意框架感知**（Angular/React 绑定点、template literal 上下文）。
- 上下文匹配：HTML/属性/event handler/JS 字符串/URL，7+ 上下文分别选 payload。
- 校验：`dalfox` + 浏览器验证（Playwright），按 context 确认能触发弹窗/请求劫持。

## 4. 命令注入
- 元字符探测、盲检测；空格/引号绕过。
- 验证：OOB 回连（interactsh / dnslog，公网通道如 `AIMY_OOB_DOMAIN`）。

## 5. SSRF
- 探测 9 种 scheme（http/https/file/gopher/dict 等）；
- 云元数据：AWS IMDSv1/v2、GCP、Azure、阿里云（需支持 IMDSv2 token 头）。
- 协议滥用与 IP 绕过（十进制/八进制/IPv6/重定向）。
- **多跳链**：SSRF→Redis/SQL/Docker/K8s 协议转换做横向。

## 6. XXE
- classic / blind OOB / SVG 上传 / XInclude / PHP filter。
- OOB 走 `http://<自己控制的host>/` 外带。

## 7. SSTI
- 引擎指纹（Jinja2/Twig/Freemarker/Pebble/Mako/ERB），不同引擎 RCE 链不同。

## 工具链
`curl`(兜底) · `sqlmap`(确认后) · `dalfox` · `ffuf` · `gf` · `interactsh-client` · Playwright。
缺失工具优雅降级：用 curl 手工构造，记录"建议安装"警告。

## 产出物
按注入类型分目录：`sqli/ · nosqli/ · xss/ · cmdi/ · ssrf/ · xxe/ · ssti/`，含 PoC、证据截图、确认的 payload 与回显/延时/回连记录。