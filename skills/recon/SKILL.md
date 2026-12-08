---
name: "recon"
description: "侦察与信息收集：资产发现、指纹识别、子域/端点收集、JS 分析、内容发现。在开始任何渗透或 SRC 众测前调用，为后方攻击面 skill 提供输入。"
---

# 侦察与信息收集（Recon）

融合了 frendysanusi 的侦察阶段、DouglasRao 的 web-recon 工具链、Claude-Red 的 OSINT 方法论与 Prohao42 的版本指纹/CVE 匹配。

## 流程

### 1. 被动资产枚举
- 子域：`subfinder / assetfinder / findomain / amass`，可加 `puredns` 做 DNS 爆破。
- 告警：子域名接管检测（CNAME + DNS 未配置）。

### 2. 存活与指纹
- 解析 + 存活 + 截图：`httpx`、`dnsx`、`gowitness`。
- WAF 识别：`wafw00f`。
- 版本指纹 + CVE 匹配：识别响应头/错误页版本，匹配已知产品 CVE。**注意：版本命中只是线索，须在后方 skill 证明 sink 可达。**

### 3. CMS 识别
- WordPress `wpscan`、Drupal、Joomla、宝塔等面板特征识别。

### 4. URL 与参数收集
- `waybackurls / gau / katana / hakrawler / paramspider` + `gf` 模式提取。
- JS 分析：source map、密钥扫描、暴露的 git 目录（`goop`）、敏感文件。

### 5. 内容发现
- `feroxbuster / ffuf`，根据策略自动选择 SecLists 词典。

### 6. 云端资产
- 子域 `meg` + `gf` 找 S3/云存储桶，检查公开读写。

## 产出物（统一写盘）
`live_hosts.txt · urls/ · gf_*.txt · js/secrets.json · content/ · vulns/nuclei.txt · screenshots/ · evidence/`

供 `web-injection`、`web-architectural`、`auth-api-security` 读取，不做重复枚举。

## OSINT 方法论
- 结构化收集：人员/组织/基础设施/技术栈四象限。
- 工具：`theHarvester`、`maltego`、`spiderfoot`。
- 阶段门禁：被动探完后才进入主动指纹。

## 原则
- **先被动后主动**，避免打草惊蛇。
- 每条枚举命令结果落盘，服务断点续跑。