---
name: "privilege-escalation"
description: "权限提升：Linux/Windows 提权、容器逃逸、K8s Pod 逃逸。获得低权限 shell 后提升至 root/系统权限时加载。"
---

# 权限提升（Privilege Escalation）

综合 ymaine 的提权方法论与 Claude-Red 的 privesc 清单。核心：**按 glibc/OS/内核版本适配攻击**。

## 通用流程
1. 本机枚举：`whoami /all`（Windows）或 `/proc/self/status` cap（Linux）、用户/网络/服务/计划任务、SUID/文件能力、cron。
2. 版本识别：确认内核版本 / OS 版本 / glibc 版本（决定漏洞利用可用性）。
3. 按版本建模：glibc ≥ 2.34 移除某些 hook（如 `__free_hook`/`__malloc_hook`），堆/任意写目标随之改变。

## Linux 提权
- 可写 sudo 规则、sudo 通配符绕过。
- SUID + GTFOBins（有效利用方案）。
- 文件能力（`cap_setuid` 等）。
- cron / systemd 定时任务篡改。
- 内核漏洞：按版本搜 CVE 并验证 PoC 可用。

## Windows 提权
- Potato 家族（SeImpersonate → RoguePotato/SweetPotato）。
- 服务配置错误（不安全的服务路径/权限）。
- DLL 劫持。
- UAC 绕过（枚举可用的 UAC-ME bypass 手段）。
- 未及时卸载补丁的已知 CVE。

## 容器逃逸
- 特权容器、`--privileged`。
- Docker socket 挂载（`/var/run/docker.sock`）。
- capabilities 滥用、`runc`/`runc-cve`。
- 内核隔离绕过（nsenter、cgroups release_agent）。

## K8s Pod 逃逸
- RBAC 滥用（创建 pod、`pods/exec`）、kubelet API。
- etcd 访问、CRD 利用、ServiceAccount token 滥用。

## 原则
- 每次提权尝试记录"失败/成功"与证据；未经确认不写入报告。
- 影响较大的系统级利用先评估稳定性，避免打崩目标。

## 产出物
`enum/ · exploits/(按版本) · proof/(whoami、id、hashcat 成功输出)`。