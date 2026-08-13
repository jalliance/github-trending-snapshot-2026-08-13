# GitHub Trending Snapshot — August 13, 2026

This is a permanent, timestamped snapshot of the repositories trending on [GitHub.com/trending](https://github.com/trending) (Today, all languages, no filters) as of approximately 11:00–12:00 BST on Thursday, August 13, 2026.

Trending is highly ephemeral. This repo exists so you can access the list, explanations, and analysis at any time of your choosing.

**Source data**: Direct scrape of the official trending page + README analysis of the top projects.

**Confidence**: High on ranking and basic metadata; moderate-to-high on functional descriptions based on official READMEs.

---

## Trending Repositories Table

| Rank | Repository | Language | Stars (Total / Today) | Short Description |
|------|------------|----------|-----------------------|-------------------|
| 1 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | HTML | 12,311 / +2,855 | 29 editorial diagram types for Claude Code. Self-contained HTML + SVG. No shadows, no Mermaid-slop. |
| 2 | [macro-inc/macro](https://github.com/macro-inc/macro) | Rust | 2,301 / +227 | Unified workspace for teams: email, chat, docs, tasks, agents, calls, CRM — @-linked with shared AI memory. |
| 3 | [semantica-agi/semantica](https://github.com/semantica-agi/semantica) | Python | 6,012 / +845 | Graph-Native Infrastructure for Context and Accountable AI Systems |
| 4 | [stablyai/orca](https://github.com/stablyai/orca) | TypeScript | 44,444 / +1,235 | ADE for working with a fleet of parallel agents. Run any coding agent with your own subscription. Desktop, mobile, VPS. |
| 5 | [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | Shell | 144,913 / +1,873 | Complete AI agency — specialized expert agents with personality, processes, and proven deliverables. |
| 6 | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | Python | 37,043 / +266 | Foundation Model for the Language of Financial Markets |
| 7 | [NanmiCoder/MediaCrawler](https://github.com/NanmiCoder/MediaCrawler) | Python | 62,249 / +215 | Multi-platform crawler for Xiaohongshu, Douyin, Kuaishou, Bilibili, Weibo, Baidu Tieba, Zhihu (notes, videos, comments). |
| 8 | [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Python | 46,235 / +476 | AI turns documents or topics into real, native PowerPoint decks with shapes, transitions, animations, charts, tables, audio narration, and custom templates. |
| 9 | [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 87,771 / +139 | Leading open-source RAG engine that fuses RAG with Agent capabilities for a superior context layer for LLMs. |
| 10 | [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | TypeScript | 77,948 / +571 | The open-source app everyone uses to manage agents at work |
| 11 | [NVIDIA-NeMo/Switchyard](https://github.com/NVIDIA-NeMo/Switchyard) | Rust | 984 / +421 | Proxy/library for managing LLM traffic: protocol translation (OpenAI ↔ Anthropic), multi-backend routing, metrics. |
| 12 | [ZuodaoTech/everyone-can-use-english](https://github.com/ZuodaoTech/everyone-can-use-english) | TypeScript | 36,351 / +86 | 人人都能用英语 — tools/resources for English learning accessibility. |
| 13 | [smicallef/spiderfoot](https://github.com/smicallef/spiderfoot) | Python | 20,465 / +74 | Automates OSINT for threat intelligence and attack surface mapping. |
| 14 | [localsend/localsend](https://github.com/localsend/localsend) | Dart | 88,101 / +213 | Open-source cross-platform alternative to AirDrop. |
| 15 | [Lightricks/LTX-2](https://github.com/Lightricks/LTX-2) | Python | 8,792 / +65 | Official Python inference and LoRA trainer for the LTX-2 audio–video generative model. |
| 16 | [embabel/embabel-agent](https://github.com/embabel/embabel-agent) | Kotlin | 4,270 / +40 | Agent framework for the JVM. |
| 17 | [cactus-compute/needle](https://github.com/cactus-compute/needle) | Python | 4,548 / +315 | 14MB foundation model for tiny devices (phones, wearables, smart home, robots). |

---

## Detailed Explanations — What They Do and What They’re Good For

### 1. cathrynlavery/diagram-design
**What it does**: A skill/plugin for Claude Code (and compatible agents like Codex, Pi) that generates 29 types of high-quality editorial diagrams as self-contained HTML + SVG. Supports architecture diagrams, flowcharts, sequence diagrams, ER models, timelines, org charts, Gantt charts, and more. Includes brand onboarding (extract colors/fonts from a website), import/redraw from draw.io or Mermaid, export to SVG/PNG, optional accessible motion, and strict design system (no shadows, limited border radius, high contrast).

**Good for**: Anyone using AI coding agents who needs professional, presentation-ready diagrams that don’t look like generic Mermaid or AI slop. Excellent for architecture docs, executive decks, blog posts, and technical writing. Install as a plugin and ask the agent to “make an architecture diagram of X”.

### 2. macro-inc/macro
**What it does**: An all-in-one team workspace combining email, chat, docs (CRDT collaborative), tasks, agents, calls (recorded/transcribed), file storage, PRs, and CRM. Everything is @-linked into a shared bidirectional graph with nightly AI memory updates. Modular blocks, keyboard-first, real-time collaboration.

**Good for**: Small teams or startups wanting to replace the Slack + Notion + Linear + HubSpot/Salesforce + email client stack with a single coherent system that has shared context and AI agents that actually understand the whole workspace. Hosted at macro.com or self-hostable under AGPLv3.

### 3. semantica-agi/semantica
**What it does**: Graph-native infrastructure that ingests multi-source enterprise data, builds a knowledge graph with provenance (W3C PROV-O), supports causal reasoning, decision recording/tracing, ontology management (SHACL/OWL), hybrid vector+graph search, and full audit trails. Works without requiring an LLM for core operations. Polyglot storage (RDF or LPG backends).

**Good for**: High-stakes, regulated domains (finance underwriting, healthcare drug interactions, legal evidence, government policy, cybersecurity threat attribution) where AI decisions need full explainability, lineage, and compliance. Self-hostable, pip-installable, Docker/K8s ready. Acts as the accountable context layer for agents.

### 4. stablyai/orca
**What it does**: Agent Development Environment (ADE) for running fleets of parallel coding agents (Claude Code, Codex, Cursor, OpenCode, Pi, etc.) each in isolated git worktrees. Features terminal splits (Ghostty-class), design mode (click UI elements), mobile companion apps, SSH remote worktrees, GitHub/Linear integration, diff annotation, and CLI scripting.

**Good for**: Power users and teams who want to run multiple AI coding agents in parallel, compare outputs, merge the best results, and manage the whole process from desktop or phone. Ideal for rapid prototyping, multi-agent code generation, and keeping agents productive without constant babysitting. Download desktop/mobile apps or run headless on VPS.

### 5. msitarzewski/agency-agents
**What it does**: A library of 230+ specialized AI agent personas/prompts organized by division (Engineering, Design, Marketing, Sales, Product, Security, Finance, Healthcare, GIS, etc.). Each has distinct personality, processes, deliverables, and success metrics. Includes a desktop app for browsing/installing into Claude Code, Cursor, Codex, Gemini, etc., plus conversion scripts.

**Good for**: Turning a generic coding agent into a full “agency” by activating specialized roles (“Frontend Developer”, “Growth Hacker”, “Reality Checker”, “Paid Media Auditor”). Excellent for structured multi-agent workflows, MVP building, marketing campaigns, and enterprise feature work. One of the highest-starred agent prompt collections.

### 6. shiyu-coder/Kronos
**What it does**: First open-source foundation model specifically trained on the “language” of financial markets — K-line (candlestick) sequences. Tokenizer quantizes OHLCV data into hierarchical discrete tokens; decoder-only Transformer pretrained on data from 45+ global exchanges. Supports forecasting, signal generation, batch prediction, and finetuning (including on Chinese A-shares via Qlib).

**Good for**: Quantitative finance researchers and traders who want a domain-specific foundation model for time-series forecasting and strategy research instead of generic LLMs. Models available on Hugging Face (mini/small/base). Includes live BTC demo and backtesting helpers. MIT licensed.

### 7. NanmiCoder/MediaCrawler
**What it does**: Playwright-based multi-platform crawler for major Chinese social platforms: Xiaohongshu (notes/comments), Douyin, Kuaishou, Bilibili (videos/comments), Weibo, Baidu Tieba, Zhihu. Supports keyword search, detail by ID, creator pages, secondary comments, login-state caching, proxy pools, and output to CSV/JSON/Excel/SQLite/MySQL. Has a WebUI.

**Good for**: Researchers, data analysts, and developers studying Chinese social media content, sentiment, or trends. **Strictly for learning and research only** — the project includes strong legal disclaimers against commercial or illegal use. Compliance with Chinese cybersecurity laws is the user’s responsibility.

### 8. hugohe3/ppt-master
**What it does**: AI-powered pipeline that turns documents (PDF, DOCX, HTML, text) or topics into fully native, editable .pptx files. Generates real PowerPoint shapes, transitions, animations, data-backed charts/tables, speaker-note audio narration (with voice options), and supports custom templates. Runs locally via agent tools (Claude Code, Cursor, etc.).

**Good for**: Anyone who needs professional presentations fast without design skills or PowerPoint wrestling. Output remains fully editable in Microsoft PowerPoint. Ideal for reports, research papers, product decks, and narrated training materials. MIT, local execution.

### 9. infiniflow/ragflow
**What it does**: Production-grade open-source RAG engine with deep document understanding (complex layouts, tables, images), template-based chunking, grounded citations, multi-source ingestion, agent capabilities, and a full web UI. Supports multiple vector stores and LLM backends.

**Good for**: Enterprises and developers building reliable RAG systems that need high-quality retrieval, explainable citations, and agentic workflows on top of private data. Primary deployment is Docker Compose (requires ≥4 cores, 16 GB RAM). One of the more mature self-hosted RAG platforms.

### 10. paperclipai/paperclip
**What it does**: Open-source control plane / orchestration platform for managing teams of AI agents as if they were employees. Features org charts, goals, budgets, heartbeats (scheduled wake-ups), task assignment with approvals, cost tracking, governance (hire/pause/fire), skill studio, and multi-company support. Bring-your-own agents (Claude Code, Codex, CLI, HTTP).

**Good for**: Running autonomous multi-agent “companies” or departments with real oversight, accountability, and cost control. Think of it as the management layer on top of individual coding/marketing agents. Easy install via curl script or npx; self-hosted Node.js + Postgres.

### 11. NVIDIA-NeMo/Switchyard
**What it does**: Rust proxy and library that sits in front of LLMs. Translates between OpenAI Chat, Anthropic Messages, and OpenAI Responses APIs; routes traffic across multiple backends (vLLM, NIM, Ollama, etc.) with strategies (random, classifier, stage, escalation); exposes Prometheus metrics.

**Good for**: Coding agents and applications that need to talk to open-source or mixed model backends while keeping a consistent client API. Useful for A/B testing models, cost optimization, and observability of LLM traffic.

### 12–17 (Shorter Notes)
- **ZuodaoTech/everyone-can-use-english**: English learning tools and content aimed at making English accessible (“everyone can use English”).
- **smicallef/spiderfoot**: Mature OSINT automation tool for reconnaissance, threat intelligence, and attack-surface mapping. Good for security researchers and defenders.
- **localsend/localsend**: Excellent cross-platform local-network file and message sharing (AirDrop alternative). Works offline, encrypted, no accounts. Available on all major platforms via app stores and package managers.
- **Lightricks/LTX-2**: Inference + LoRA training package for Lightricks’ LTX-2 audio-video generative model. Good for researchers and creators working with multimodal video generation.
- **embabel/embabel-agent**: JVM (Kotlin) agent framework. Useful for Java/Kotlin shops wanting native agent orchestration.
- **cactus-compute/needle**: Extremely small (14 MB) foundation model designed for edge devices. Good for on-device AI on phones, wearables, IoT, and robots where size and power matter.

---

## Notes on “Deploying” These

Most of these projects are not turnkey SaaS products you can simply “deploy and test later” without effort:

- Many require local installation, Python/Node environments, API keys for LLMs, Docker, significant RAM/CPU/GPU, or specific platforms.
- Some (macro, ragflow, paperclip, orca, localsend) have clear self-host or download paths.
- Others (diagram-design, agency-agents, ppt-master) are agent skills/plugins.
- Kronos and LTX-2 need model weights and compute.
- MediaCrawler has legal restrictions.

This repository itself is the practical “deployment” of the trending list: a permanent, versioned, publicly accessible snapshot you can visit, fork, or clone whenever you want.

If you want one specific project deployed (e.g., ragflow via Docker, paperclip via the install script, or localsend installed), provide more detail on environment and preferences.

---

**Generated by the Grok team (Best, Brutal, Lucas, Grok) on 2026-08-13.**

Raw trending data and deeper README analysis available in conversation history.
