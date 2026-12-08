---
name: "auth-api-security"
description: "认证与 API 安全：认证绕过、密码重置、JWT/OAuth/OIDC/SAML、IDOR/BOLA/BFLA、API 侦察、GraphQL。面对登录/令牌/越权/API 授权类场景加载。"
---

# 认证与 API 安全（Auth & API）

综合 ymaine 的 auth/api 方法论、Claude-Red 的 auth 技能、Prohao42 的 JWT/双会话/TypeConfusion 模块。

## 1. 认证机制
- 认证绕过：逻辑缺陷（响应篡改）、默认凭据、2FA 绕过（重放/绕过防重放）、密码重置（Host 头注入、用户枚举、token 泄露）。
- 会话：固定/不可变、弱 cookie、token 在 URL/Referer 泄露。

## 2. JWT
- 攻击：`alg:none`、RS256→HS256 密钥混淆、`kid` 注入、claim 篡改、弱密钥爆破。
- 检测与破解：解析 header/payload/signature，验签算法与密钥强度。

## 3. OAuth / OIDC / SAML
- redirect URI 滥用、state 缺失、PKCE 降级、token 泄漏。
- SAML：响应签名缺失/重放/XSW。

## 4. 越权：IDOR / BOLA / BFLA
- 顺序 ID / UUID 收集 / GraphQL node / HPP 枚举。
- **双会话 BOLA**：用两个身份（低权限/高权限）对同一资源做差分比对，JSON 字段级 diff，识别越权写。
- 多身份矩阵：`session_matrix` 多会话跨权限横比。

## 5. API 侦察
- OpenAPI/Swagger、GraphQL introspection（放枚举 BOLA/批量攻击前）。
- 端点/方法/服务发现；云 API（AWS/GCP 签名、IMDS）。

## 6. GraphQL
- introspection 滥用、批量（batching）放大、alias 隐蔽 IDOR、`_validation`/cost 绕过。

## 7. 类型混淆 / Mass Assignment
- 参数覆盖（`role=admin`）、批量赋值敏感字段、TOCTOU 竞态在授权校验上的绕过。

## 工具链
`curl`(兜底) · `jwt_tool` · 自写双会话差分脚本 · `postman`/`burp` MCP（API 目标）。

## 原则
- 越权类一律走差分与本底对照（负对照/双身份）。
- 认证绕过验证后再进 API 深度测试，所有发现过验证门。

## 产出物
`auth/ · jwt/ · oauth/ · idor/ · api/`，含双会话差分结果、BOLA 确认、PoC 与证据截图。