# src-whitehat-flow

SRC 合规白帽漏洞挖掘全流程 Skill。

## 定位

只在 **SRC Safe Harbor 白名单范围内**做**只读、非破坏性**测试，发现漏洞**经平台上报**。
本 Skill 明确**不包含任何「规避监测 / 反检测 / 绕过 WAF / 伪装流量」内容**——合规测试的流量天然无害，无需伪装。

## 流程

1. 前置确认（白名单 + Safe Harbor + 法律边界）
2. 被动侦察（证书透明度 + DoH，不打目标）
3. 选目标（优先有公开注册入口的资产）
4. 只读验证（DevTools 抓接口，测越权/未授权/信息泄露）
5. 防幻觉判定（判定未授权前必须排除所有鉴权因素）
6. CVSS 定级（FIRST 官方公式）
7. 报告撰写（官方等级命名、客观危害、图文一致、脱敏、去 AI 味）

## 铁律

- 只在白名单域内测试
- 只读、非破坏
- 不爆破、不撞库、不批量枚举
- 不测企业 IAM / SSO / OTP
- 不碰他人账号
- **不做反检测**（不隐藏流量、不绕 WAF、不伪造 UA/IP）
- 发现漏洞经平台上报

## 导入方式

- **SpaceAgent / Spacebot**：从本仓库导入，会扫描 `skills/src-whitehat-flow/SKILL.md`。
- **Claude Code 插件入口**：本仓库含 `.claude-plugin/plugin.json`，技能在 `skills/` 目录。

许可证：MIT
