### Hi there 👋

I build small, local-first open-source tools for developers working with AI coding agents.

> **⚡ AI Subscriptions & API Relay — [slavaai.top](https://slavaai.top/?lang=en)**
>
> - **中文：** 有需要 AI 订阅或 API 中转的朋友，可以看看 **[Slava AI 算力站（slavaai.top）](https://slavaai.top/?lang=zh)**
> - **English:** Need AI subscriptions or an API relay? Visit **[slavaai.top](https://slavaai.top/?lang=en)**
> - **Русский:** Подписки на ИИ-сервисы и доступ к API через прокси: **[slavaai.top](https://slavaai.top/?lang=ru)**

---

## Local-First Agent Toolkit

*Configure once. Work across agents. Stay in control.*

<p align="center">
  <a href="https://littlepeter52012.github.io/agent-toolkit/">
    <img alt="Local-First Agent Toolkit — One quiet desk for all your AI coding assistants" src="assets/toolkit-series-en.png" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://littlepeter52012.github.io/agent-toolkit/"><img alt="Toolkit Website" src="https://img.shields.io/badge/Series%20Website-agent--toolkit-0d9488?style=flat-square"></a>
  <a href="https://github.com/LittlePeter52012/agent-sync"><img alt="agent-sync" src="https://img.shields.io/badge/agent--sync-AGPL--3.0-2563eb?style=flat-square"></a>
  <a href="https://github.com/LittlePeter52012/agent-watchdog"><img alt="agent-watchdog" src="https://img.shields.io/badge/agent--watchdog-AGPL--3.0-0d9488?style=flat-square"></a>
  <a href="https://github.com/LittlePeter52012/skill-router"><img alt="skill-router" src="https://img.shields.io/badge/skill--router-MIT-d97706?style=flat-square"></a>
</p>

| What I want to solve | Tool | Visibility |
|---|---|---|
| Define shared Skills, MCP servers, and rules in one local place | [Agent Hub Template](https://github.com/LittlePeter52012/agent-sync/tree/main/templates/hub) (`agent-sync init`) | **Private** (on your machine) |
| Sync configuration cleanly across Claude Code, Codex, Cursor, Antigravity & more | [agent-sync](https://github.com/LittlePeter52012/agent-sync) | Open Source · zero deps |
| Supervise long-running agents & wake reviewers when idle (queues when a draft is detected) | [agent-watchdog](https://github.com/LittlePeter52012/agent-watchdog) | Open Source · zero deps |
| Route 300+ local `SKILL.md` files in `<50ms` | [skill-router](https://github.com/LittlePeter52012/skill-router) (`skrt`) | Open Source · optional |

> **Your configuration always stays yours.** Public repositories ship only generic tools and starter templates; your Hub stays private on your machine and credentials stay in each product's own auth store. Dedicated series website: **[littlepeter52012.github.io/agent-toolkit ↗](https://littlepeter52012.github.io/agent-toolkit/)**

### Other open-source tools

- [wolai-mcp](https://github.com/LittlePeter52012/wolai-mcp) — MCP server for Wolai (我来) notes and databases
- [tunnel](https://github.com/LittlePeter52012/tunnel) — SSH port forwarding that picks the LAN or remote host for you (`brew install LittlePeter52012/tap/tunnel`)
