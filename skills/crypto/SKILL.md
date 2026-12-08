---
name: "crypto"
description: "密码学攻击：哈希长度扩展、RSA 缺陷、padding oracle、ECB 操纵、弱 PRNG、古典密码、密码学实现攻击。面对加密/签名/口令存储可逆时加载。"
---

# 密码学攻击（Crypto）

综合 ymaine 的 crypto 方法论（含格密码/古典密码）与 Claude-Red 的 crypto-attacks/tls-attacks。

## 对称缺陷
- ECB 操纵：块重排、cut-and-paste。
- padding oracle：利用反馈明文。
- CBC bit-flipping。

## 哈希攻击
- 长度扩展（MD5/SHA1/SHA256 无长度限制场景）。
- 加盐/无盐表（彩虹表/字典）、弱口令爆破。
- 哈希破解上下文：对 HMAC/口令进行 gezellig 暴力（配合 hashcat/john）。

## RSA
- 小公钥指数、e=3 低指数、共同模数（common modulus）、已知部分明文/共用素数。
- Wiener/格攻击（共私钥、在常见无 padding 场景）。

## 弱随机
- 弱 PRNG 预测（C 的 rand、土壤种子）、时间种子的语言 rand。
- 迭代 IV/非随机 nonce 的 GMAC/etc.

## TLS/SSL
- POODLE、DROWN、Heartbleed、0-RTT 重放、证书固定绕过（配合移动端）。

## 古典密码（CTF/教学）
- 凯撒、维吉尼亚、栅栏、Playfair、摩斯等频率/结构分析。

## 实现攻击
- 密钥管理缺陷（硬编码、弱派生）、不安全的随机、时序侧信道（缩小到可测）。
- 密码误用：ECB+CBC 混用、低熵密钥。

## 原则
- 一切破解以"能否拿可控优势"为准；纯理论（无实际攻击面）不列为成果。
- 依赖版本/语言实现，先确认再定攻击。

## 产出物
`confirmed/`（攻击名、条件复现、破解结果），未成功的记录为"无法破解-环境限制"。