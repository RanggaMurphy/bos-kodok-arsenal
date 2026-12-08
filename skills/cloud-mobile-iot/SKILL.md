---
name: "cloud-mobile-iot"
description: "多云/移动端/IoT-OT 安全：云提权与元数据滥用、Android/iOS 应用测试、IoT 固件与协议。针对云租户、移动 App 或嵌入式目标时加载。"
---

# 云 / 移动端 / IoT（Cloud · Mobile · IoT）

综合 Claude-Red 的 cloud/mobile/iot 分类与 Prohao42 的云元数据模块。

## 多云（AWS / Azure / GCP）
- **提权**：IAM 过度授权、服务角色滥用、托管身份（IMDS token）。
- **元数据滥用**：IMDSv1/v2、云元数据泄露（配合 SSRF）。
- **跨账户 pivot**：role assumption、共享存储桶、KMS 密钥。
- CSPM 规避：日志抑制、S3 公开读写检测。

## 移动端（Android / iOS）
- Frida 动态 hook、证书固定绕过。
- 存储明文/弱加密、SharedPreferences/Keychain。
- 生物识别缺陷、deep link / intent 暴露、IPC 越权。
- 反编译与字符串/密钥提取。

## IoT / OT
- 硬件接口（UART/JTAG）、固件提取、辅以 RTOS 分析。
- 固件漏洞：硬编码凭据、不安全的 OTA、调试口。
- ICS 协议、MQTT/CoAP 未加密/无鉴权。
- 固件解包与 diff：firmware-mod-kit / binwalk。

## 原则
- 云/IoT 目标强依赖厂商边界与租户隔离，先确认授权与影响边界。
- 刻意避免对生产中的跨租户设备做破坏性操作。

## 产出物
`cloud/(IAM、元数据点、存储桶) · mobile/(frida 脚本、漏洞点) · iot/(固件、接口)`。