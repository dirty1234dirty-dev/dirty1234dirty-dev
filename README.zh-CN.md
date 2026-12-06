<div align="center">
  <img src="assets/profile-banner.png" alt="OLITHM — Agent Skills, LLM Tooling, Cross-platform Software" width="100%">
</div>

<p align="center"><a href="README.en.md">English</a> · <a href="README.md">繁體中文</a> · <b>简体中文</b></p>

<h1 align="center">OLITHM</h1>

<p align="center">
  <b>Agent Skills · LLM Tooling · Cross-platform Software</b><br>
  把工作流做成可交付、可验证、可维护的工具。
</p>

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=home"><img src="https://img.shields.io/badge/官方网站-olithm.com-4F9DFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="官方网站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-全部项目-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="全部项目"></a>
  <a href="https://www.olithm.com/support"><img src="https://img.shields.io/badge/合作洽询-客服入口-8B5CF6?style=for-the-badge&logo=discord&logoColor=white" alt="合作洽询"></a>
</p>

<p align="center">
  <a href="#olithmrouter">OlithmRouter</a> · <a href="#繁体中文">繁体中文</a> · <a href="#mousai-atelier--十个-agent-skills">Mousai Atelier</a> · <a href="#english">English</a>
</p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img alt="Public repositories" src="https://img.shields.io/badge/public%20repos-16-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="CONTRIBUTORS.md"><img alt="Contributors wall" src="https://img.shields.io/badge/contributors-wall-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

---

<a id="olithmrouter"></a>

## OlithmRouter · 统一 LLM API 中转站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=router">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-hero-dark.png">
      <img src="assets/router-hero-light.png" alt="OlithmRouter — 统一 LLM API 中转站：一个 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

**[OlithmRouter](https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=router)** 是 OLITHM 自营的统一 LLM API 中转站：**一个 API Key、一个 Base URL**，同一个域名原生支持 **OpenAI、Anthropic、Gemini** 三种协议，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi、MiniMax 等模型，以及生图与语音模型。Codex、Claude Code、Gemini CLI、OpenCode、OpenClaw、CC-Switch 等客户端，**只改一行 Base URL** 就能接入，既有代码不动。

> **第一次使用**：[注册帐号](https://olithm.com/login?utm_source=github&utm_medium=profile&utm_campaign=router) → [储值](https://olithm.com/wallet?utm_source=github&utm_medium=profile&utm_campaign=router)（美元计费、无最低消费、余额不过期）→ [取得 API Key](https://olithm.com/keys?utm_source=github&utm_medium=profile&utm_campaign=router) → 到[模型广场](https://olithm.com/models?utm_source=github&utm_medium=profile&utm_campaign=router)选分组与模型。不想手动设置，就下载 [OlithmRouter Connect](https://github.com/dirty1234dirty-dev/OLAPIConnect) 一键配置。

| 特点 | 说明 |
| --- | --- |
| **三协议，一个入口** | OpenAI `/v1`、Anthropic `/v1/messages`、Gemini `/v1beta` 在同一个域名上，网关自动互转 |
| **稳定分组可用率 99%+** | 多供应商轮换兜底；只有上游真出错（断线、报错、总超时）才切换，首字慢不换、不丢长上下文 |
| **模型绝不降级** | 请求直达已验证上游，绝不静默替换模型 |
| **隐私保护** | API 密钥、私钥块、邮箱、手机号、银行卡、身分证号与 IP 在送往上游前换成占位符，回复时在网关还原 |
| **计费透明** | 缓存命中只收缓存价；单价、分组倍率、实际扣费逐条写入用量日志，可导出 CSV |
| **低价与稳定双信道** | 低价渠道走批量信道、稳定渠道挂多家厂商；主流模型常见为官方价 2–5 折，即时价格见[模型广场](https://olithm.com/models?utm_source=github&utm_medium=profile&utm_campaign=router) |
| **随充随用** | 美元计费、无最低消费、无月费、余额不过期；支付宝 / 微信 / 加密货币 / Pay by Card |
| **团队与密钥治理** | 成员月度额度与超额拦截、团队密钥集中分发；单把密钥可设消费上限、时间窗上限、并发上限与 IP 名单 |

**常驻模型家族**：GPT-6.1（Sol / Terra / Astra）与 GPT-6.2 Astra、GPT-6 Luna、Claude Opus / Sonnet / Haiku 5.5 与 Claude Fable 5、Gemini 3 / 3.5 / 3.6 / 4 系列、Grok 4.5–4.7、DeepSeek V4 / V4.1、Kimi K3.1、GLM 5.2 / 5.3、MiniMax M3，另含生图（Flux、GPT Image）与 TTS 模型；完整清单与即时价格见[模型广场](https://olithm.com/models?utm_source=github&utm_medium=profile&utm_campaign=router)。

```bash
# OpenAI 兼容：Codex、OpenAI SDK 与各类兼容客户端（macOS / Linux）
export OPENAI_BASE_URL="https://hk.olithm.com/v1"
export OPENAI_API_KEY="sk-..."

# Claude Code
export ANTHROPIC_BASE_URL="https://hk.olithm.com"
export ANTHROPIC_AUTH_TOKEN="sk-..."

# Gemini CLI（Gemini 原生 /v1beta）
export GOOGLE_GEMINI_BASE_URL="https://hk.olithm.com/v1beta"
export GEMINI_API_KEY="sk-..."
```

完整接入方式（PowerShell、Python、TypeScript、Go、Java、Rust、PHP、Ruby、OpenCode、CC-Switch、OpenClaw）见 [API 文档](https://olithm.com/docs?utm_source=github&utm_medium=profile&utm_campaign=router)。

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=router"><img src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="官网"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=profile&utm_campaign=router"><img src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=for-the-badge" alt="模型广场"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=profile&utm_campaign=router"><img src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E6%8E%A5%E5%85%A5%E6%95%99%E5%AD%B8-0A84FF?style=for-the-badge" alt="API 文档"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="下载客户端"></a>
  <a href="https://www.olithm.com/invite"><img src="https://img.shields.io/badge/%E9%82%80%E8%AB%8B%E8%BF%94%E7%8F%BE-%E6%8E%A8%E5%BB%A3%E5%88%86%E6%88%90-8B5CF6?style=for-the-badge" alt="邀请返现"></a>
</p>

---


<a id="繁体中文"></a>

## 关于 OLITHM

我是 OLITHM，独立开发者。我在做三件事：

- **把工作流变成技能**：把反复使用的提示词、SOP 与领域方法，整理成 Agent 能自动发现、正确触发、可验收的 Skill。
- **把 LLM 接入变成基础设施**：用一个 API Key 接上多种模型与协议，让成本、延迟、可用率与用量都能被看见。
- **把工具做成打开就能用**：跨平台下载器、网盘直链、桌面客户端，少一点设置，多一点实际产出。

> 第一次来，建议先看 [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry)。它不教你某个领域，而是教你怎么把一个工作流变成可被 Agent 自动加载的技能。

## Mousai Atelier · 十个 Agent Skills

<div align="center">
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories">
    <img src="assets/series-banner.png" alt="Mousai Atelier — Ten standalone Agent Skills" width="100%">
  </a>
</div>

十个独立、可自动触发的 Agent Skills。拆开，每个都能单独安装、单独使用、单独发布；合起来，是一套从灵感到交付的工作台。全部 MIT 授权。

| # | 项目 | 交付什么 | 你会说 |
|---|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 镜头表、风格锁、视频提示词、成片 QA | 「帮我做一支解说动画」 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 2D 可玩切片、精灵图、关卡节奏、数值平衡 | 「做个 2D 像素游戏」 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 文献回顾、阅读卡、稿件、审稿回复 | 「做文献回顾」 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 图稿契约、期刊风格图、可编辑 PPTX | 「画论文示意图」 |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 选题、调研、长文、去 AI 味、多平台改写 | 「想小红书选题」 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海报、信息图、演示文稿、Logo、公众号排版 | 「帮文章排版」 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色设置、画风蒸馏、批量生成、质检 | 「设计角色三视图」 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 变更计划、合并冲突、架构图、PR 摘要 | 「写技术变更计划」 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 路线、检查表、交接 | 「Blender 硬表面建模」 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | SKILL.md、触发词、路由测试、评测与维护 | 「做一个会自动触发的 skill」 |

## 产品与服务

| 产品 | 一句话 | 入口 |
|---|---|---|
| **OlithmRouter** | 统一 LLM API 中转：OpenAI / Anthropic / Gemini 三协议，一个 Key 接入。 | [olithm.com](https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=router) |
| **OlithmRouter Connect** | 一键把 OlithmRouter 接入 Codex / Claude Code / Gemini CLI / OpenCode 的 Windows 客户端。 | [GitHub](https://github.com/dirty1234dirty-dev/OLAPIConnect) |
| **OL网盘助手** | 免帐号、不限速的网盘直链解析与下载器；Windows / Android。 | [GitHub](https://github.com/dirty1234dirty-dev/OLpanDownloader-release) |
| **Multi-Function Downloader** | 跨平台高速下载器：YouTube / Bilibili / TikTok、多连接加速。 | [GitHub](https://github.com/dirty1234dirty-dev/OLdownloader) |

## 正在做

- **Mousai Atelier**：十个技能的文档、范例、路由测试与示范媒体，持续补强可交接性。
- **OlithmRouter**：把多供应商路由、缓存、用量与团队预算做成更透明的 LLM 基础设施。
- **Agent tooling**：研究技能如何被正确加载、如何避免互抢、如何用评测而不是感觉来维护。

## 工具箱

<p>
  <img src="https://img.shields.io/badge/Agent%20Skills-8B5CF6?style=flat-square" alt="Agent Skills">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white" alt="Qt">
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare">
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI">
  <img src="https://img.shields.io/badge/Anthropic-C2410C?style=flat-square&logo=anthropic&logoColor=white" alt="Anthropic">
  <img src="https://img.shields.io/badge/Gemini-1D4ED8?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini">
</p>

<!-- community:start -->
## 贡献者与赞助

<p align="center">
  <a href="CONTRIBUTORS.md">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/dirty1234dirty-dev&max=100&columns=16" alt="OLITHM 系列贡献者" />
  </a>
</p>

[系列贡献墙](CONTRIBUTORS.md) 汇整 15 个系列与产品仓库的开发者；每个项目 README 也有自己的即时 contrib.rocks 墙。

- [参与贡献](CONTRIBUTING.md)：修正链接、改善排版、补充英文翻译、回报文档错误
- [行为准则](CODE_OF_CONDUCT.md)：让讨论保持专业、友善、可协作
- [安全性政策](SECURITY.md)：敏感问题请私下回报
- [支持与赞助](SUPPORT.md)：取得协助、企业合作、客制技能
- [赞助方案](SPONSORS.md)：个人赞助、企业赞助与合作方式
- [Discussions](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/discussions)：提问、分享作品、投票选下一批功能

如果这些项目帮你省下时间，欢迎按 Star、分享给需要的人，或通过 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值额度可同时用于 OlithmRouter 中转，也视为赞助） 支持后续维护。
<!-- community:end -->

## 联系

- **官网**：[olithm.com](https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=contact)
- **GitHub**：[@dirty1234dirty-dev](https://github.com/dirty1234dirty-dev)
- **合作 / 客服**：[www.olithm.com/support](https://www.olithm.com/support)
- **储值**：[www.olithm.com](https://www.olithm.com/)（支付宝 / 微信 / 加密货币 / Pay by Card）
- **邀请返现**：[www.olithm.com/invite](https://www.olithm.com/invite)
- **开源授权**：Mousai Atelier 系列以 MIT 发布；请保留授权声明。

---

<a id="english"></a>

## English

OLITHM is an independent studio building **agent skills, LLM tooling, and cross-platform software**.

**[OlithmRouter](https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=router)** is our own unified LLM API gateway: **one API key and one Base URL** for GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi, and more. A single domain speaks the OpenAI, Anthropic, and Gemini protocols natively, so Codex, Claude Code, Gemini CLI, and OpenCode connect by changing one line. Stable groups hold a 99%+ availability rate, failover only triggers on real upstream errors, models are never silently downgraded, and usage is metered and itemised. [Register](https://olithm.com/login?utm_source=github&utm_medium=profile&utm_campaign=router) → [top up](https://olithm.com/wallet?utm_source=github&utm_medium=profile&utm_campaign=router) → [get an API key](https://olithm.com/keys?utm_source=github&utm_medium=profile&utm_campaign=router).

**Mousai Atelier** is a collection of ten standalone, auto-triggering Agent Skills. Each project ships its own `SKILL.md`, human-readable guide, method references, examples, demo image and 15-second video, and MIT license. They work independently; install only the one you need. Topics cover motion direction, 2D games, academic writing, research figures, content, visual design, character art, developer workflows, DCC/3D, and skill engineering.

The product side includes **OlithmRouter** (a unified LLM API gateway for OpenAI, Anthropic and Gemini protocols), **OL网盘助手** (no-login cloud-drive direct-link downloader), **Multi-Function Downloader** (cross-platform high-speed downloader), and **OLAPI Connect** (one-click client for Codex, Claude Code, Gemini CLI and OpenCode).

Start with [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) if you want to turn a workflow into a skill, or visit [olithm.com](https://olithm.com/) for the products and services.


<details>
<summary>🔎 关键词索引 / Keyword index（点开展开 · for search engines）</summary>

**中文**：便宜API · 廉价API · API中转站 · AI中转站 · 大模型API · LLM API · OpenAI中转 · ChatGPT中转 · Claude中转 · Gemini中转 · DeepSeek中转 · GPT API · Claude API · Claude Code 镜像 · Codex 镜像 · Gemini CLI 中转 · OpenAI 反向代理 · 免翻墙API · 国内可用API · 台湾API · 香港API · AI网关 · API网关 · 统一入口 · 一个Key调用所有模型 · 按量计费 · 缓存计费 · 阶梯计价 · 稳定不掉线 · 自动切换 · 高可用 · 用量日志 · 团队预算 · 网盘下载 · 网盘直链 · 百度网盘不限速 · 夸克网盘下载 · 迅雷链接解析 · 天翼云盘 · 阿里云盘直链 · 123云盘 · 城通网盘 · UC网盘 · 联通云盘 · 在线播放 · 多功能下载器 · YouTube下载 · B站下载 · TikTok下载 · Agent Skill · 技能工程 · 提示词工程

**English**: cheap api · cheap llm api · cheap openai api · cheap claude api · budget llm · affordable llm api · llm api gateway · ai gateway · openai proxy · openai reverse proxy · claude proxy · gemini proxy · deepseek api · claude api · openai-compatible endpoint · api relay · api aggregator · multi-provider llm · pay-as-you-go llm · prompt caching · streaming api · stable llm api · llm api china · no-vpn llm · codex proxy · claude code proxy · claude code mirror · gemini cli proxy · opencode · api for agents · agent skills · claude code skills · codex skills · skill engineering · prompt engineering · netdisk downloader · baidu pan downloader · quark downloader · xunlei link parser · direct link parser · unlimited speed download · multi-function downloader · youtube downloader · bilibili downloader · tiktok downloader

</details>


---

<div align="center">
  <sub>OLITHM · Mousai Atelier · 2026 · Built with care, shipped with evidence.</sub>
</div>
