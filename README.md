<div align="center">
  <img src="assets/profile-banner.png" alt="OLITHM — Agent Skills, LLM Tooling, Cross-platform Software" width="100%">
</div>

<p align="center"><a href="README.en.md">English</a> · <b>繁體中文</b></p>

<h1 align="center">OLITHM</h1>

<p align="center">
  <b>Agent Skills · LLM Tooling · Cross-platform Software</b><br>
  把工作流做成可交付、可驗證、可維護的工具。
</p>

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=home"><img src="https://img.shields.io/badge/官方網站-olithm.com-4F9DFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="官方網站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-全部專案-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="全部專案"></a>
  <a href="https://www.olithm.com/support"><img src="https://img.shields.io/badge/合作洽詢-客服入口-8B5CF6?style=for-the-badge&logo=discord&logoColor=white" alt="合作洽詢"></a>
</p>

<p align="center">
  <a href="#olithmrouter">OlithmRouter</a> · <a href="#繁體中文">繁體中文</a> · <a href="#mousai-atelier--十個-agent-skills">Mousai Atelier</a> · <a href="#english">English</a>
</p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img alt="Public repositories" src="https://img.shields.io/badge/public%20repos-15-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="CONTRIBUTORS.md"><img alt="Contributors wall" src="https://img.shields.io/badge/contributors-wall-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=funding&utm_campaign=dirty1234dirty-dev"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

---

<a id="olithmrouter"></a>

## OlithmRouter · 統一 LLM API 中轉站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=router">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-hero-dark.png">
      <img src="assets/router-hero-light.png" alt="OlithmRouter — 統一 LLM API 中轉站：一個 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

**[OlithmRouter](https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=router)** 是 OLITHM 自營的統一 LLM API 中轉站：**一個 API Key、一個 Base URL**，同一個域名原生支援 **OpenAI、Anthropic、Gemini** 三種協議，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi、MiniMax 等模型，以及生圖與語音模型。Codex、Claude Code、Gemini CLI、OpenCode、OpenClaw、CC-Switch 等客戶端，**只改一行 Base URL** 就能接入，既有程式碼不動。

> **第一次使用**：[註冊帳號](https://olithm.com/login?utm_source=github&utm_medium=profile&utm_campaign=router) → [儲值](https://olithm.com/wallet?utm_source=github&utm_medium=profile&utm_campaign=router)（美元計費、無最低消費、餘額不過期）→ [取得 API Key](https://olithm.com/keys?utm_source=github&utm_medium=profile&utm_campaign=router) → 到[模型廣場](https://olithm.com/models?utm_source=github&utm_medium=profile&utm_campaign=router)選分組與模型。不想手動設定，就下載 [OlithmRouter Connect](https://github.com/dirty1234dirty-dev/OLAPIConnect) 一鍵配置。

| 特點 | 說明 |
| --- | --- |
| **三協議，一個入口** | OpenAI `/v1`、Anthropic `/v1/messages`、Gemini `/v1beta` 在同一個域名上，網關自動互轉 |
| **穩定分組可用率 99%+** | 多供應商輪換兜底；只有上游真出錯（斷線、報錯、總超時）才切換，首字慢不換、不丟長上下文 |
| **模型絕不降級** | 請求直達已驗證上游，絕不靜默替換模型 |
| **隱私保護** | API 金鑰、私鑰塊、郵箱、手機號、銀行卡、身分證號與 IP 在送往上游前換成佔位符，回覆時在網關還原 |
| **計費透明** | 快取命中只收快取價；單價、分組倍率、實際扣費逐條寫入用量日誌，可匯出 CSV |
| **低價與穩定雙通道** | 低價渠道走批量通道、穩定渠道掛多家廠商；主流模型常見為官方價 2–5 折，即時價格見[模型廣場](https://olithm.com/models?utm_source=github&utm_medium=profile&utm_campaign=router) |
| **隨充隨用** | 美元計費、無最低消費、無月費、餘額不過期；支付寶 / 微信 / 加密貨幣 / Pay by Card |
| **團隊與金鑰治理** | 成員月度額度與超額攔截、團隊金鑰集中分發；單把金鑰可設消費上限、時間窗上限、並發上限與 IP 名單 |

**常駐模型家族**：GPT-6.1（Sol / Terra / Astra）與 GPT-6.2 Astra、GPT-6 Luna、Claude Opus / Sonnet / Haiku 5.5 與 Claude Fable 5、Gemini 3 / 3.5 / 3.6 / 4 系列、Grok 4.5–4.7、DeepSeek V4 / V4.1、Kimi K3.1、GLM 5.2 / 5.3、MiniMax M3，另含生圖（Flux、GPT Image）與 TTS 模型；完整清單與即時價格見[模型廣場](https://olithm.com/models?utm_source=github&utm_medium=profile&utm_campaign=router)。

```bash
# OpenAI 相容：Codex、OpenAI SDK 與各類相容客戶端（macOS / Linux）
export OPENAI_BASE_URL="https://hk.olithm.com/v1"
export OPENAI_API_KEY="sk-..."

# Claude Code
export ANTHROPIC_BASE_URL="https://hk.olithm.com"
export ANTHROPIC_AUTH_TOKEN="sk-..."

# Gemini CLI（Gemini 原生 /v1beta）
export GOOGLE_GEMINI_BASE_URL="https://hk.olithm.com/v1beta"
export GEMINI_API_KEY="sk-..."
```

完整接入方式（PowerShell、Python、TypeScript、Go、Java、Rust、PHP、Ruby、OpenCode、CC-Switch、OpenClaw）見 [API 文檔](https://olithm.com/docs?utm_source=github&utm_medium=profile&utm_campaign=router)。

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=router"><img src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="官網"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=profile&utm_campaign=router"><img src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=for-the-badge" alt="模型廣場"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=profile&utm_campaign=router"><img src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E6%8E%A5%E5%85%A5%E6%95%99%E5%AD%B8-0A84FF?style=for-the-badge" alt="API 文檔"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="下載客戶端"></a>
  <a href="https://www.olithm.com/invite"><img src="https://img.shields.io/badge/%E9%82%80%E8%AB%8B%E8%BF%94%E7%8F%BE-%E6%8E%A8%E5%BB%A3%E5%88%86%E6%88%90-8B5CF6?style=for-the-badge" alt="邀請返現"></a>
</p>

---


<a id="繁體中文"></a>

## 關於 OLITHM

我是 OLITHM，獨立開發者。我在做三件事：

- **把工作流變成技能**：把反覆使用的提示詞、SOP 與領域方法，整理成 Agent 能自動發現、正確觸發、可驗收的 Skill。
- **把 LLM 接入變成基礎設施**：用一個 API Key 接上多種模型與協議，讓成本、延遲、可用率與用量都能被看見。
- **把工具做成打開就能用**：跨平台下載器、網盤直鏈、桌面客戶端，少一點設定，多一點實際產出。

> 第一次來，建議先看 [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry)。它不教你某個領域，而是教你怎麼把一個工作流變成可被 Agent 自動載入的技能。

## Mousai Atelier · 十個 Agent Skills

<div align="center">
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories">
    <img src="assets/series-banner.png" alt="Mousai Atelier — Ten standalone Agent Skills" width="100%">
  </a>
</div>

十個獨立、可自動觸發的 Agent Skills。拆開，每個都能單獨安裝、單獨使用、單獨發布；合起來，是一套從靈感到交付的工作台。全部 MIT 授權。

| # | 專案 | 交付什麼 | 你會說 |
|---|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 鏡頭表、風格鎖、影片提示詞、成片 QA | 「幫我做一支解說動畫」 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 2D 可玩切片、精靈圖、關卡節奏、數值平衡 | 「做個 2D 像素遊戲」 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 文獻回顧、閱讀卡、稿件、審稿回覆 | 「做文獻回顧」 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 圖稿契約、期刊風格圖、可編輯 PPTX | 「畫論文示意圖」 |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 選題、調研、長文、去 AI 味、多平台改寫 | 「想小紅書選題」 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海報、信息圖、簡報、Logo、公眾號排版 | 「幫文章排版」 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色設定、畫風蒸餾、批量生成、質檢 | 「設計角色三視圖」 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 變更計畫、合併衝突、架構圖、PR 摘要 | 「寫技術變更計畫」 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 路線、檢查表、交接 | 「Blender 硬表面建模」 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | SKILL.md、觸發詞、路由測試、評測與維護 | 「做一個會自動觸發的 skill」 |

## 產品與服務

| 產品 | 一句話 | 入口 |
|---|---|---|
| **OlithmRouter** | 統一 LLM API 中轉：OpenAI / Anthropic / Gemini 三協議，一個 Key 接入。 | [olithm.com](https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=router) |
| **OlithmRouter Connect** | 一鍵把 OlithmRouter 接入 Codex / Claude Code / Gemini CLI / OpenCode 的 Windows 客戶端。 | [GitHub](https://github.com/dirty1234dirty-dev/OLAPIConnect) |
| **OL网盘助手** | 免帳號、不限速的網盤直鏈解析與下載器；Windows / Android。 | [GitHub](https://github.com/dirty1234dirty-dev/OLpanDownloader-release) |
| **Multi-Function Downloader** | 跨平台高速下載器：YouTube / Bilibili / TikTok、多連線加速。 | [GitHub](https://github.com/dirty1234dirty-dev/OLdownloader) |

## 正在做

- **Mousai Atelier**：十個技能的文件、範例、路由測試與示範媒體，持續補強可交接性。
- **OlithmRouter**：把多供應商路由、快取、用量與團隊預算做成更透明的 LLM 基礎設施。
- **Agent tooling**：研究技能如何被正確載入、如何避免互搶、如何用評測而不是感覺來維護。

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
## 貢獻者與贊助

<p align="center">
  <a href="CONTRIBUTORS.md">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/dirty1234dirty-dev&max=100&columns=16" alt="OLITHM 系列貢獻者" />
  </a>
</p>

[系列貢獻牆](CONTRIBUTORS.md) 彙整 15 個公開倉庫的開發者；每個專案 README 也有自己的即時 contrib.rocks 牆。

- [參與貢獻](CONTRIBUTING.md)：修正連結、改善排版、補充英文翻譯、回報文件錯誤
- [行為準則](CODE_OF_CONDUCT.md)：讓討論保持專業、友善、可協作
- [安全性政策](SECURITY.md)：敏感問題請私下回報
- [支援與贊助](SUPPORT.md)：取得協助、企業合作、客製技能
- [贊助方案](SPONSORS.md)：個人贊助、企業贊助與合作方式
- [Discussions](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/discussions)：提問、分享作品、投票選下一批功能

如果這些專案幫你省下時間，歡迎按 Star、分享給需要的人，或透過 [olithm.com](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=dirty1234dirty-dev) 支持後續維護。
<!-- community:end -->

## 聯絡

- **官網**：[olithm.com](https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=contact)
- **GitHub**：[@dirty1234dirty-dev](https://github.com/dirty1234dirty-dev)
- **合作 / 客服**：[www.olithm.com/support](https://www.olithm.com/support)
- **儲值**：[www.olithm.com](https://www.olithm.com/)（支付寶 / 微信 / 加密貨幣 / Pay by Card）
- **邀請返現**：[www.olithm.com/invite](https://www.olithm.com/invite)
- **開源授權**：Mousai Atelier 系列以 MIT 釋出；請保留授權聲明。

---

<a id="english"></a>

## English

OLITHM is an independent studio building **agent skills, LLM tooling, and cross-platform software**.

**[OlithmRouter](https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=router)** is our own unified LLM API gateway: **one API key and one Base URL** for GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi, and more. A single domain speaks the OpenAI, Anthropic, and Gemini protocols natively, so Codex, Claude Code, Gemini CLI, and OpenCode connect by changing one line. Stable groups hold a 99%+ availability rate, failover only triggers on real upstream errors, models are never silently downgraded, and usage is metered and itemised. [Register](https://olithm.com/login?utm_source=github&utm_medium=profile&utm_campaign=router) → [top up](https://olithm.com/wallet?utm_source=github&utm_medium=profile&utm_campaign=router) → [get an API key](https://olithm.com/keys?utm_source=github&utm_medium=profile&utm_campaign=router).

**Mousai Atelier** is a collection of ten standalone, auto-triggering Agent Skills. Each project ships its own `SKILL.md`, human-readable guide, method references, examples, demo image and 15-second video, and MIT license. They work independently; install only the one you need. Topics cover motion direction, 2D games, academic writing, research figures, content, visual design, character art, developer workflows, DCC/3D, and skill engineering.

The product side includes **OlithmRouter** (a unified LLM API gateway for OpenAI, Anthropic and Gemini protocols), **OL网盘助手** (no-login cloud-drive direct-link downloader), **Multi-Function Downloader** (cross-platform high-speed downloader), and **OLAPI Connect** (one-click client for Codex, Claude Code, Gemini CLI and OpenCode).

Start with [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) if you want to turn a workflow into a skill, or visit [olithm.com](https://olithm.com/) for the products and services.


<details>
<summary>🔎 關鍵詞索引 / Keyword index（點開展開 · for search engines）</summary>

**中文**：便宜API · 廉价API · API中转站 · AI中转站 · 大模型API · LLM API · OpenAI中转 · ChatGPT中转 · Claude中转 · Gemini中转 · DeepSeek中转 · GPT API · Claude API · Claude Code 镜像 · Codex 镜像 · Gemini CLI 中转 · OpenAI 反向代理 · 免翻墙API · 国内可用API · 台湾API · 香港API · AI网关 · API网关 · 统一入口 · 一个Key调用所有模型 · 按量计费 · 缓存计费 · 阶梯计价 · 稳定不掉线 · 自动切换 · 高可用 · 用量日志 · 团队预算 · 网盘下载 · 网盘直链 · 百度网盘不限速 · 夸克网盘下载 · 迅雷链接解析 · 天翼云盘 · 阿里云盘直链 · 123云盘 · 城通网盘 · UC网盘 · 联通云盘 · 在线播放 · 多功能下载器 · YouTube下载 · B站下载 · TikTok下载 · Agent Skill · 技能工程 · 提示词工程

**English**: cheap api · cheap llm api · cheap openai api · cheap claude api · budget llm · affordable llm api · llm api gateway · ai gateway · openai proxy · openai reverse proxy · claude proxy · gemini proxy · deepseek api · claude api · openai-compatible endpoint · api relay · api aggregator · multi-provider llm · pay-as-you-go llm · prompt caching · streaming api · stable llm api · llm api china · no-vpn llm · codex proxy · claude code proxy · claude code mirror · gemini cli proxy · opencode · api for agents · agent skills · claude code skills · codex skills · skill engineering · prompt engineering · netdisk downloader · baidu pan downloader · quark downloader · xunlei link parser · direct link parser · unlimited speed download · multi-function downloader · youtube downloader · bilibili downloader · tiktok downloader

</details>


---

<div align="center">
  <sub>OLITHM · Mousai Atelier · 2026 · Built with care, shipped with evidence.</sub>
</div>
