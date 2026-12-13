<div align="center">
  <img src="assets/profile-banner.png" alt="OLITHM — Agent Skills, LLM Tooling, Cross-platform Software" width="100%">
</div>

<h1 align="center">OLITHM</h1>

<p align="center">
  <b>Agent Skills · LLM Tooling · Cross-platform Software</b><br>
  Turning workflows into tools that can be delivered, verified, and maintained.
</p>

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=home"><img src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-all%20projects-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="All projects"></a>
  <a href="https://www.olithm.com/support"><img src="https://img.shields.io/badge/support-contact-8B5CF6?style=for-the-badge&logo=discord&logoColor=white" alt="Support"></a>
</p>

<p align="center"><b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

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

## OlithmRouter · Unified LLM API Gateway

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=router">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-hero-dark.png">
      <img src="assets/router-hero-light.png" alt="OlithmRouter — unified LLM API gateway: one key for GPT, Claude, and Gemini" width="100%">
    </picture>
  </a>
</div>

**[OlithmRouter](https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=router)** is our own unified LLM API gateway: **one API key, one Base URL**. A single domain speaks the **OpenAI, Anthropic, and Gemini** protocols natively and serves GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi, MiniMax, and more, plus image and speech models. Welfare groups go from **0.01×** the official price; mainstream models on the low-price and stable channels commonly cost 20–50% of official. Codex, Claude Code, Gemini CLI, OpenCode, OpenClaw, CC-Switch, and other clients connect by **changing one line of Base URL**; your existing code stays as it is.

> **New here?** [Create an account](https://olithm.com/login?utm_source=github&utm_medium=profile&utm_campaign=router) → [top up](https://olithm.com/wallet?utm_source=github&utm_medium=profile&utm_campaign=router) (billed in USD, no minimum spend, balance never expires) → [get an API key](https://olithm.com/keys?utm_source=github&utm_medium=profile&utm_campaign=router) → pick a group and model in the [model catalog](https://olithm.com/models?utm_source=github&utm_medium=profile&utm_campaign=router). Prefer not to configure by hand? Download [OlithmRouter Connect](https://github.com/dirty1234dirty-dev/OLAPIConnect) for one-click setup.

| Highlight | What it means |
| --- | --- |
| **Three protocols, one entry point** | OpenAI `/v1`, Anthropic `/v1/messages`, and Gemini `/v1beta` on a single domain; the gateway translates between them |
| **99%+ availability on stable groups** | Multiple providers rotate as backup; failover triggers only on real upstream errors (disconnects, error responses, total timeouts). A slow first token is not a reason to switch, so long context is never thrown away |
| **Models are never downgraded** | Requests reach verified upstreams directly; models are never silently swapped |
| **Privacy protection** | API keys, private key blocks, email addresses, phone numbers, bank cards, ID numbers, and IPs are replaced with placeholders before reaching the upstream and restored in the reply |
| **Transparent billing** | Cache hits are billed at the cache price; unit price, group multiplier, and actual charge are itemised in the usage log and exportable as CSV |
| **Low-price and stable channels** | Welfare groups go from **0.01×** the official price; low-price groups run on bulk channels and stable groups sit behind several vendors, with mainstream models commonly costing 20–50% of the official price. See the [model catalog](https://olithm.com/models?utm_source=github&utm_medium=profile&utm_campaign=router) for live prices |
| **Pay as you go** | Billed in USD with no minimum spend, no monthly fee, and a balance that never expires; Alipay / WeChat Pay / crypto / Pay by Card |
| **Team and key governance** | Per-member monthly quotas with automatic blocking, centrally issued team keys, and per-key spending caps, time-window caps, concurrency caps, and IP lists |

**Model families on the platform**: GPT-6.1 (Sol / Terra / Astra) and GPT-6.2 Astra, GPT-6 Luna, Claude Opus / Sonnet / Haiku 5.5 and Claude Fable 5, Gemini 3 / 3.5 / 3.6 / 4, Grok 4.5–4.7, DeepSeek V4 / V4.1, Kimi K3.1, GLM 5.2 / 5.3, MiniMax M3, plus image generation (Flux, GPT Image) and TTS models; see the [model catalog](https://olithm.com/models?utm_source=github&utm_medium=profile&utm_campaign=router) for the full list and live prices.

```bash
# OpenAI-compatible: Codex, OpenAI SDKs, and compatible clients (macOS / Linux)
export OPENAI_BASE_URL="https://hk.olithm.com/v1"
export OPENAI_API_KEY="sk-..."

# Claude Code
export ANTHROPIC_BASE_URL="https://hk.olithm.com"
export ANTHROPIC_AUTH_TOKEN="sk-..."

# Gemini CLI (native /v1beta)
export GOOGLE_GEMINI_BASE_URL="https://hk.olithm.com/v1beta"
export GEMINI_API_KEY="sk-..."
```

Full setup guides (PowerShell, Python, TypeScript, Go, Java, Rust, PHP, Ruby, OpenCode, CC-Switch, OpenClaw) are in the [API docs](https://olithm.com/docs?utm_source=github&utm_medium=profile&utm_campaign=router).

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=router"><img src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=profile&utm_campaign=router"><img src="https://img.shields.io/badge/models-live%20pricing-2EA043?style=for-the-badge" alt="Model catalog"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=profile&utm_campaign=router"><img src="https://img.shields.io/badge/API%20docs-get%20started-0A84FF?style=for-the-badge" alt="API docs"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect/releases/latest"><img src="https://img.shields.io/badge/Windows%20client-one--click%20setup-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download client"></a>
  <a href="https://www.olithm.com/invite"><img src="https://img.shields.io/badge/referrals-cashback-8B5CF6?style=for-the-badge" alt="Invite and earn"></a>
</p>

---


## About OLITHM

I am OLITHM, an independent developer. I work on three things:

- **Turning workflows into skills** — packaging repeated prompts, SOPs, and domain methods into Agent Skills that are discoverable, correctly triggered, and reviewable.
- **Making LLM access infrastructure** — connecting multiple models and protocols through one API key, with cost, latency, availability, and usage visible.
- **Making tools that open and work** — desktop clients and developer tools with less setup and more output.

> New here? Start with [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry). It does not teach a domain; it teaches you how to turn a workflow into a skill your agent can load automatically.

## Mousai Atelier · Ten Agent Skills

<div align="center">
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories">
    <img src="assets/series-banner.png" alt="Mousai Atelier — Ten standalone Agent Skills" width="100%">
  </a>
</div>

Ten independent, auto-triggering Agent Skills. Separately, each one installs, runs, and ships on its own. Together, they form a workbench from idea to delivery. All ten are AGPL-3.0-licensed.

| # | Project | What it delivers | You might say |
|---|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | Shot tables, style locks, video prompts, edit QA | “Make an explainer animation” |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 2D playable slice, sprites, level pacing, balance | “Build a 2D pixel game” |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | Literature review, reading cards, drafts, review replies | “Do a literature review” |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | Figure contracts, journal-style figures, editable PPTX | “Draw a paper schematic” |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | Topics, research, long-form drafts, de-AI editing | “Give me content topics” |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | Posters, infographics, decks, logos, article layout | “Lay out this article” |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | Character sheets, style distillation, batch QC | “Design a character turnaround” |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | Change plans, merge triage, diagrams, PR summaries | “Write a technical change plan” |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush routes, checklists, handoff | “Model a hard-surface mech” |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | SKILL.md, triggers, routing tests, evaluation, maintenance | “Build an auto-triggering skill” |

## Products and services

| Product | One line | Entry |
|---|---|---|
| **OlithmRouter** | Unified LLM API gateway: OpenAI, Anthropic, and Gemini protocols through one key. | [olithm.com](https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=router) |
| **OlithmRouter Connect** | One-click Windows client that connects OlithmRouter to Codex, Claude Code, Gemini CLI, and OpenCode. | [GitHub](https://github.com/dirty1234dirty-dev/OLAPIConnect) |

## Currently building

- **Mousai Atelier** — strengthening the documentation, examples, routing tests, and demo media of the ten skills so they are easier to hand off.
- **OlithmRouter** — making multi-provider routing, caching, usage, and team budgets more transparent LLM infrastructure.
- **Agent tooling** — studying how skills are loaded, how to prevent them from competing for the same trigger, and how to maintain them with evaluations instead of intuition.

## Toolbox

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
## Contributors and sponsorship

<p align="center">
  <a href="CONTRIBUTORS.md">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/dirty1234dirty-dev&max=100&columns=16" alt="OLITHM series contributors" />
  </a>
</p>

The [series contributors wall](CONTRIBUTORS.md) aggregates developers across the 15 series and product repositories. Every project README also carries its own live contrib.rocks wall.

- [Contributing](CONTRIBUTING.md): fix links, improve layout, add English copy, report documentation bugs
- [Code of Conduct](CODE_OF_CONDUCT.md): keep discussions professional, welcoming, and workable
- [Security policy](SECURITY.md): report sensitive issues privately
- [Support and sponsorship](SUPPORT.md): get help, discuss partnerships, request a custom skill
- [Sponsorship options](SPONSORS.md): individual and company sponsorship
- [Discussions](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/discussions): ask questions, share work, vote on the roadmap

If these projects save you time, star them, share them with someone who needs them, or support maintenance through [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) or [olithm.com/me](https://www.olithm.com/me) (credit top-ups are usable through the OlithmRouter relay and count as sponsorship).
<!-- community:end -->

## Contact

- **Website**: [olithm.com](https://olithm.com/?utm_source=github&utm_medium=profile&utm_campaign=contact)
- **GitHub**: [@dirty1234dirty-dev](https://github.com/dirty1234dirty-dev)
- **Support / partnerships**: [www.olithm.com/support](https://www.olithm.com/support)
- **Top up**: [www.olithm.com](https://www.olithm.com/) (Alipay / WeChat Pay / crypto / Pay by Card)
- **Referral cashback**: [www.olithm.com/invite](https://www.olithm.com/invite)
- **Open-source license**: Mousai Atelier is released under AGPL-3.0; keep the license notice and provide corresponding source when you offer a modified version as a network service.


## Star history

<p align="center">
  <a href="https://star-history.com/#dirty1234dirty-dev/dirty1234dirty-dev&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dirty1234dirty-dev/dirty1234dirty-dev&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=dirty1234dirty-dev/dirty1234dirty-dev&type=Date" alt="Star history of dirty1234dirty-dev" width="600">
    </picture>
  </a>
</p>

<details>
<summary>🔎 關鍵詞索引 / Keyword index（點開展開 · for search engines）</summary>

**中文**：便宜API · 廉价API · API中转站 · AI中转站 · 大模型API · LLM API · OpenAI中转 · ChatGPT中转 · Claude中转 · Gemini中转 · DeepSeek中转 · GPT API · Claude API · Claude Code 镜像 · Codex 镜像 · Gemini CLI 中转 · OpenAI 反向代理 · 免翻墙API · 国内可用API · 台湾API · 香港API · AI网关 · API网关 · 统一入口 · 一个Key调用所有模型 · 按量计费 · 缓存计费 · 阶梯计价 · 0.01倍率 · 福利分组 · 稳定不掉线 · 自动切换 · 高可用 · 用量日志 · 团队预算 · Agent Skill · 技能工程 · 提示词工程

**English**: cheap api · cheap llm api · cheap openai api · cheap claude api · budget llm · affordable llm api · llm api gateway · ai gateway · openai proxy · openai reverse proxy · claude proxy · gemini proxy · deepseek api · claude api · openai-compatible endpoint · api relay · api aggregator · multi-provider llm · pay-as-you-go llm · prompt caching · streaming api · stable llm api · llm api china · no-vpn llm · codex proxy · claude code proxy · claude code mirror · gemini cli proxy · opencode · api for agents · agent skills · claude code skills · codex skills · skill engineering · prompt engineering

</details>


---

<div align="center">
  <sub>OLITHM · Mousai Atelier · 2026 · Built with care, shipped with evidence.</sub>
</div>
