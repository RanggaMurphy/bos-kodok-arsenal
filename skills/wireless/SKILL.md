---
name: "wireless"
description: "无线网络安全：WiFi(WPA2/3/EAP/WPS/Evil-Twin/Deauth)、BLE、Zigbee、Z-Wave、LoRa/sub-GHz 攻击。针对无线网络评估与设备渗透时加载。"
---

# 无线网络安全（Wireless）

综合 Claude-Red 的完整无线技能集（本分类的显著优势），覆盖 802.11 到 sub-GHz。

## WiFi（802.11）
- **侦察**：适配器配置、Monitor 模式、多频段空域测绘。
- **WPA2-PSK**：握手捕获、PMKID 提取、hashcat 破解。
- **WPA3-SAE**：transition-mode 降级、Dragonblood、侧信道。
- **WPA-Enterprise**（802.1X/EAP）：凭据中继、evil-twin RADIUS、证书滥用。
- **WPS**：Pixie Dust 离线攻击、在线 PIN 爆破、厂商 PIN 预测。
- **Evil-Twin**：KARMA / Mana、captive portal 凭据捕获、MITM。
- **KRACK / FragAttacks**：supplicant 漏洞测试。
- **Deauth/Disassoc**：定向/广播帧，PMF 感知。

## 蓝牙
- **LE**：GATT 枚举、配对降级、嗅探、MITM。
- **Classic**：SDP 探测、KNOB 攻击、BlueBorne、HID spoofing。

## 802.15.4 网状网络
- Zigbee/Thread/Matter：KillerBee、Touchlink 委托滥用、ZCL 注入。
- Z-Wave：S0 密钥派生、S2 委托攻击、hub 跳板。

## LoRaWAN / sub-GHz
- ABP/OTAA 攻击、KeeLoq、固定码重放、TPMS。

## 原则
- 无线攻击先做**本地合法合规**判断（仅自有/授权设备）。
- 每项验证保持可复现记录（握手、抓包、破解耗时）。

## 产出物
`air/ · captures/ · cracked-hashes/ · auths/`，含破解口令与证据。