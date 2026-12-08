---
name: "active-directory"
description: "Active Directory 与内网攻击：Kerberos 攻击、ADCS ESC1-13、ACL 滥用、NTLM 中继、横向移动、隧道。面向 AD/域内网渗透任务加载。"
---

# Active Directory 与内网攻击（AD）

综合 ymaine 的 AD 方法论、Claude-Red 的 AD 攻击面与 DouglasRao 的 AD 三条链（recon→exploitation→postexploitation）编排。工具依赖 impacket / netexec / BloodHound。

## 阶段 1：侦察（读 recon 产物）
- 主机发现：`nmap` 扫 DC（88/389/445/5985 等）+ /24 ping sweep + rustscan。
- 未认证枚举：`enum4linux-ng` null session、`rpcclient`、`smbclient` 共享、LDAP 匿名绑定、`kerbrute` 用户枚举。
- 认证枚举：`netexec/crackmapexec` 凭据校验、`ldapdomaindump`、`bloodhound-python`（全部对象+zip）、AS-REP 可疑账、Kerberoastable SPN。

## 阶段 2：凭据攻击
- AS-REP Roasting（无凭据）、Kerberoasting、口令喷洒（先查锁定策略）、hashcat/john 破解。
- `GetNPUsers` / `GetUserSPNs`（impacket）。
- 凭据验证横扫：`netexec` SMB+WinRM 全子网，标记 `(Pwn3d!)` 主机。

## 阶段 3：域接管
- DCSync（`impacket-secretsdump`）、krbtgt 提取、Golden/Silver Ticket。

## 阶段 4：高级利用
- Kerberos：ASREP/Kerberoast、委派（非约束/约束/RBCD）、金/银/钻石票据、Pass-the-Ticket。
- **ADCS ESC1-13**：证书模板滥用、NTLM 中继到 web 端点。
- ACL 滥用：BloodHound Cypher 查询，找 write DACL/owner 链。
- 混合 AAD：Entra/ADFS/ADFS token 签名、云身份提权。

## 阶段 5：横向 / 隧道
- Pass-the-Hash（psexec/smbexec/wmiexec）、Pass-the-Ticket、evil-winrm、RDP。
- 隧道：`chisel` SOCKS、SSH 隧道、端口转发。

## 原则
- 版本≠漏洞：域内 CVE（如 2022-26925、CVE 类）须证明可达。
- NetBIOS/LLMNR 毒化等主动攻击先确认范围与影响。
- 敏感凭据、票据按证据导向落盘，报告只写确认项。

## 产出物
`users.txt · hashes/(asrep|kerberoast) · bloodhound/*.zip · roots/ · tickets/ · loot/ · pivoting/`。