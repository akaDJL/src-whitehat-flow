---
name: src-whitehat-flow
description: 'SRC 合规白帽漏洞挖掘全流程：被动侦察→选目标→白盒审计→授权验证→只读验证→防幻觉判定→CVSS 定级→报告上报。全程只在 SRC Safe Harbor 白名单内做只读非破坏测试，经平台上报，不包含规避监测/反检测内容。触发词：SRC、挖洞、漏洞挖掘、白帽、越权、未授权访问、信息泄露、IDOR、逻辑漏洞、漏洞报告、CVSS 定级、复现步骤、合规工具推荐、GitHub 安全项目。'
agent_created: true
version: "2.0"
---

# src-whitehat-flow — SRC 合规白帽挖洞流程

## 核心定位

本 Skill 只做**合规授权测试**：目标必须在所在 SRC 的白名单范围内，手法只读、非破坏，
发现漏洞经平台上报。**不提供、也不讨论任何"规避监测 / 反检测 / 绕过 WAF / 伪装流量"技术。**

## 铁律（违反任何一条立即停止）

1. 只在 SRC 白名单域内测试（如 LSRC 的 `*.lenovo.com` / `*.lenovo.com.cn`）。
2. 只读、非破坏：GET 探测 + 正常浏览即可，不做写入、删除、篡改。
3. 不爆破、不撞库、不批量枚举用户、不跑目录字典。
4. 不测企业 IAM / SSO / OTP（登录撞码、绕过验证码、绕过限流都是红线）。
5. 不碰他人账号，只用自己注册的测试账号（本人手机号 + 备用号）。
6. **不做任何反检测操作**：不隐藏流量、不绕过 WAF、不伪造 UA/IP。
   授权测试的流量天然无害，一旦想伪装，就说明操作已越界，应立即停止。
7. 发现漏洞经平台上报，不私自利用、不扩散细节。

## 合规 GitHub 工具清单（2026-08-22 经 GitHub API 实时核实 star/活跃度）

> 筛选基线：只收录「不内置反检测/爆破/绕过 WAF」且面向**授权测试 / 合规审计**的项目。
> 完整清单见下方，按「AI 契合度 + 人气 + 合规」排序。

### ✅ 强烈推荐（AI 驱动 + 合规 + 高人气）

| 项目 | 仓库 | ⭐ / 活跃度 | 合规判定 | 用途 |
|---|---|---|---|---|
| **Vulnhuntr** | protectai/vulnhuntr | 2.7k｜末次提交 2025-02（稳定） | ✅ 仅对**本地源码**做静态调用链分析，**不向目标发任何请求** | AI 原生 0-day 发现（仅 Python，LLM+数据流，已实锤 ComfyUI/Langflow/Ragflow） |
| **Semgrep** | semgrep/semgrep | 16.3k｜2026-08-21（极活跃） | ✅ 纯静态、零主动探测、无反检测能力 | 通用 SAST 主力（30+ 语言，规则可 AI 生成） |
| **CodeQL** | github/codeql | 10k｜2026-08-21（活跃） | ✅ 纯静态、无主动请求 | 深度跨函数数据流分析（与 Semgrep 互补） |

### ✅ 合规实用工具（按用途）

| 用途 | 项目 | ⭐ | 合规判定 | 说明 |
|---|---|---|---|---|
| Python SAST | **Bandit** (PyCQA/bandit) | 8.2k | ✅ 纯静态 | Python 专用安全 linter，扫硬编码密码/危险函数 |
| 授权 DAST | **OWASP ZAP** (zaproxy/zaproxy) | 15.7k | ✅ 仅授权 | 业界标准主动扫描器，**只用于你有权限的目标** |
| 移动安全 | **MobSF** | 21.6k | ✅ 静态+动态 | Android/iOS/Windows 一体化评估，自测 App 用 |
| 被动侦察 | **OWASP Amass** (owasp-amass/amass) | 15k | ⚠️ 看模式 | 攻击面测绘。**只用 `-passive`**（crt.sh/CT/DoH），不跑字典爆破即合规 |
| 被动 OSINT | **lumina** (surfruit/lumina) | 活跃 2026-02 | ✅ 零请求到目标 | 纯被动：crt.sh + OTX + Wayback + GitHub 泄露 + Shodan（MIT） |

> 被动侦察类（Amass passive / lumina / crt.sh 查询）**根本不向目标发请求**，天然合规，是 SRC 前置资产梳理最佳起点。

### 🚫 已排除的越界项目（重点黑名单）

| 项目 | 热度 | 风险点 | 结论 |
|---|---|---|---|
| **ai-cyber-agent** (capture0x) | 中 | 内置「WAF/IDS Bypass」载荷混淆（URL 编码/HTML 实体/大小写混淆/注释插入） | 🚫 **禁用**。违反铁律第 6 条（任何反检测/伪装能力即越界） |
| **CAI** (aliasrobotics/cai) | 9.8k⭐ | 含 exploitation 模块、标榜「Unrestricted AI」；仓库已 archived | ⚠️ 不推荐作为合规主力，能力可越界 |
| 含 DNS 爆破/目录 fuzzing/随机 UA 旋转的 OSINT 工具 | 不一 | 主动探测 | ⚠️ 无授权即违法，勿用于 SRC 站点 |
| 「自主红队 agent」（如 Decepticon） | 新兴 | 多 agent 自主渗透/利用 | ⚠️ 偏进攻自动化，易越界，不纳入合规流程 |

## 工具合规性判定（工具 ≠ 护身符）

**核心原则：没有任何工具能"保证"你合法，合法只取决于用法 + 方法论（上面 7 条铁律）。**
工具最多做到两件事：①不内置违法能力；②写清免责声明。免责声明保护的是**作者**，不是**使用者**。

### 三问判定一个工具能不能用
1. **有没有内置反检测/伪装能力**（免杀 / 绕过 WAF / 伪造 UA·IP / 混淆流量 / 规避监测）？有 = 已越界，禁用。
2. **打的是源码还是线上目标**？静态审计源码（SAST）= 合规友好；对线上目标爆破/扫描 = 违法。
3. **目标是否有授权**？审无授权的代码、打无授权的目标，任何免责声明都救不了你。

### 结论
**合规靠的是 7 条铁律（只读、不爆破、不扫目录、只在白名单、经平台上报），不是任何 GitHub 工具。工具只是放大器。**

## 完整工作流（7 阶段 + 可直接运行命令）

```
阶段0 前置确认   → 查 SRC 白名单 + Safe Harbor，备好自己测试账号
   ↓
阶段1 被动侦察   → Amass(-passive) + lumina + crt.sh，摸清白名单内资产（零请求到目标）
   ↓
阶段2 选目标     → 优先有公开注册入口的资产，能自建测试账号
   ↓
阶段3 白盒审计   → Vulnhuntr(AI发现) + Semgrep + CodeQL + Bandit(专项)，纯静态
   ↓
阶段4 授权验证   → ZAP(网站) / MobSF(App)，仅限白名单内授权资产
   ↓
阶段5 只读人工验证 → 浏览器 DevTools 改 ID / 清 Cookie 重发，防幻觉定越权
   ↓
阶段6 定级       → CVSS 3.1 客观打分
   ↓
阶段7 报告 + 上报 → SRC 官方命名，脱敏，平台提交
```

### 阶段 0：前置确认（动手前必做）
1. 查目标 SRC 的**白名单资产范围** + **Safe Harbor 政策原文**（例：Lenovo SRC `*.lenovo.com`）。
2. 记牢法律边界：《刑法》285/286、《网络安全法》第26条、《网络产品安全漏洞管理规定》（2021-09-01 施行）。
3. 准备好**自己的测试账号**（本人手机号注册），不要用他人账号。
> ⚠️ 没确认白名单前，不要对任何域名发请求。

### 阶段 1：被动侦察（不打目标，只查公开源）
```bash
# OWASP Amass（仅 passive 模式，数据来自 crt.sh/CT/DoH，不向目标发请求）
amass enum -passive -d example.com -o amass_subdomains.txt
# 🚫 绝不要用 amass enum -active 或字典爆破，那是违法红线

# crt.sh 证书透明度（快速查子域）
curl -s "https://crt.sh/?q=%25.example.com&output=json" | jq -r '.[].name_value' | sort -u
```
- lumina（纯被动 OSINT，零请求到目标）：`git clone https://github.com/surfruit/lumina && cd lumina && pip install -r requirements.txt && python main.py -d example.com -o results.html`
- **产出**：白名单内资产清单（域名 / 存活 / 端口 / 技术栈）。

### 阶段 2：选目标
- 优先有**公开注册入口**的资产（会员中心、社区、反馈表单）→ 能自建测试账号。
- 跳过需企业身份（IT Code / 企业邮箱）才能进的资产。

### 阶段 3：白盒静态审计（有源码授权时）
> 只审计**你有权限的源码**（自有代码、客户书面授权、或开源项目 fork）。**不传密钥/商业机密到第三方 LLM**；敏感代码走 Ollama 本地模型。

```bash
# Vulnhuntr（AI 原生 0-day，仅 Python，需 Python 3.10；只做静态分析不发包）
pipx install git+https://github.com/protectai/vulnhuntr.git --python python3.10
export ANTHROPIC_API_KEY="sk-..."   # 或 OPENAI_API_KEY
vulnhuntr -r /path/to/repo/ -l claude          # 分析整个仓库
vulnhuntr -r /path/to/repo/ -a server.py -l claude   # 只分析关键文件
# 置信度 <7 大概率无漏洞；7 需人工核查；8+ 极可能有效

# Semgrep（通用 SAST，最快上手；规则可 AI 生成）
pip install semgrep
semgrep scan --config auto /path/to/repo
semgrep scan --config p/python --config p/owasp-top-ten /path/to/repo --sarif -o report.sarif

# CodeQL（深度数据流，跨函数漏洞链）
codeql database create mydb --language=python --source-root /path/to/repo
codeql database analyze mydb --format=sarif-latest --output=results.sarif github/codeql/cpp/ql/src/Security/

# Bandit（Python 专项）
pip install bandit
bandit -r /path/to/repo -f html -o bandit_report.html
```
- Semgrep 自定义规则示例（抓危险 eval）：
```yaml
rules:
  - id: dangerous-eval
    pattern: eval(...)
    message: "避免直接使用 eval，存在代码注入风险"
    languages: [python]
    severity: ERROR
```
- **产出**：候选漏洞清单（文件/行号/调用链），进入阶段 4 验证。

### 阶段 4：授权 DAST / 移动验证（仅限白名单内授权资产）
```bash
# OWASP ZAP（网站主动扫描，仅授权目标；主动发包，未授权 = 违法）
zap-cli quick-scan --self-contained --start-options "-config api.disablekey=true" \
  https://target-in-scope.example.com
# 桌面 GUI：配置浏览器代理 127.0.0.1:8080，手动浏览目标，ZAP 记录流量

# MobSF（移动 App，仅测你自己的/授权的 App）
docker run -it -p 8000:8000 opensecurity/mobile-security-framework-mobsf:latest
# 浏览器开 http://localhost:8000 → 上传 APK/IPA → 自动出静态+动态报告
```
- ⚠️ ZAP 复现白盒发现的线索即可，不要当盲扫器乱扫；MobSF 只测目标官方 App 的你自己下载副本。

### 阶段 5：只读人工验证（最关键，防幻觉）
用浏览器 DevTools 抓接口，做**只读**验证（不写、不删、不改）：
- **越权/未授权**：改 URL 里的资源 ID（如 `/api/order/1001` → `/api/order/1002`）看是否返回他人数据。
- **鉴权缺失**：清 Cookie 后用无痕窗口重发同一 GET 请求，看是否仍返回数据。
  - ⚠️ 判定「未授权」前必须排除所有鉴权因素：Cookie + session + token + IP/UA 绑定 + URL 票据（如 `sts` 会话票）。清 Cookie 仍返回 ≠ 未授权，可能还有 URL 票据兜底。
- **公共查询功能**：查保修/物流/真伪默认未鉴权 ≠ 漏洞（厂商本就公开）。判定三步：①对比官方公开渠道 ②看返回字段敏感度（无 PII 的设备元数据≈低危）③看能否批量 + 是否含 PII。
- **顺序编号可枚举**：改订单号末位±N 命中相邻真实记录 → 危害=可批量，但无 PII 的元数据枚举定级压到低危，报告如实写「不涉 PII」。

> 沙箱出口常不可达国内目标，活体验证需你在**浏览器侧**做；agent 负责给工具包 + 判定逻辑。

### 阶段 6：定级（CVSS 客观打分）
- 用 **CVSS 3.1 官方公式**（FIRST.org 计算器），不凭感觉。
- 等级用 SRC 官方命名（严重/高危/中危/低危/忽略），不用 P0-P3。
- 无 PII、只读、需特定前提的泄露，多为低危，别被「未授权」三字带高。

### 阶段 7：报告撰写 + 平台上报
- 等级用 SRC 官方命名；危害客观（如实写鉴权兜底、脱敏信息、利用前提），但讲清危害链。
- 复现步骤每步配截图，**文字与截图必须一致**（实测是什么就写什么）。
- 敏感信息脱敏：手机号打码 `187****9101`；**绝不要把 JWT/Token 贴进报告**（payload 常含明文手机号）。
- 去 AI 味：删「值得注意的是 / 综上所述」等套话。
- 在 SRC 平台提交，走官方漏洞收集流程，**不私自利用、不扩散细节**。

## 工具速查表

| 阶段 | 工具 | 合规要点 | 一条命令 |
|---|---|---|---|
| 被动侦察 | Amass | 仅 `-passive` | `amass enum -passive -d 域名 -o out.txt` |
| 被动侦察 | lumina | 零请求到目标 | `python main.py -d 域名 -o r.html` |
| 白盒审计 | Vulnhuntr | 仅静态/Python3.10 | `vulnhuntr -r 仓库 -l claude` |
| 白盒审计 | Semgrep | 纯静态 | `semgrep scan --config auto 仓库` |
| 白盒审计 | CodeQL | 纯静态 | `codeql database create db --language=py --source-root 仓库` |
| 白盒审计 | Bandit | 仅 Python | `bandit -r 仓库 -f html -o r.html` |
| 授权验证 | ZAP | 仅白名单授权目标 | `zap-cli quick-scan URL` |
| 授权验证 | MobSF | 仅测自己的 App | Docker 起 + 传 APK |
| 人工验证 | 浏览器 DevTools | 只读/不爆破 | 改 ID、清 Cookie 重发 |

## 红线速记（踩中任意一条 = 停）
🚫 不在白名单发包 ｜ 🚫 爆破/撞库/扫目录 ｜ 🚫 碰 IAM/SSO/OTP ｜ 🚫 用别人账号 ｜ 🚫 任何反检测/伪装（WAF bypass、伪造 UA/IP）｜ 🚫 未经平台上报私自利用。

**合规 = 最好的不被识别**：被动侦察不发请求、只读 GET 与正常浏览无异、不爆破就没有告警特征。

## 为什么合规测试"天然不被识别为攻击"
- 被动侦察（证书透明度 CT、公共 DoH）根本不向目标发请求。
- 只读 GET 与正常用户浏览无异，无攻击特征。
- 不爆破、不扫目录，就没有 WAF / IDS 告警特征。
- **结论：合规 = 最好的"不被识别"，不需要任何伪装技术。**

## 网络现实（agent 执行时的硬约束）
- **沙箱出口常不可达国内目标**（海外出口被墙/不可路由）：同代理下对照 example.com=200 而目标=000，即沙箱不可达，**活体只能用户在浏览器侧做**，agent 负责给工具包+判定。
- **证书警告 ≠ 不可达**：浏览器报"连接不是专用连接"说明 TCP+TLS 已连上（证书自签/过期/域名不匹配），主机实际可达；转圈/超时才是真死。
- 但**部分 API 网关可能在沙箱可达**——无凭证只读 GET 即可从沙箱直接验证"接口级未授权"，这是 agent 少数能亲自执行的高价值动作。复用其 Token 从沙箱发请求则不可取（IP 跳变易触发风控、可能锁用户会话）。
- 前端 JS 里能挖出被动侦察未收录的新子域（如 shop-pub-gateway.xxx），抓 cURL 时留意 Host。
