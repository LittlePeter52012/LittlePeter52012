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
  <a href="https://agenttools.cc/">
    <img alt="Local-First Agent Toolkit — One quiet desk for all your AI coding assistants" src="assets/toolkit-series-en.png" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://agenttools.cc/"><img alt="Toolkit Website" src="https://img.shields.io/badge/Website-agenttools.cc-0d9488?style=flat-square"></a>
  <a href="https://github.com/LittlePeter52012/agent-toolkit"><img alt="agent-toolkit" src="https://img.shields.io/badge/Series%20Hub-agent--toolkit-0f172a?style=flat-square"></a>
  <a href="https://github.com/LittlePeter52012/agent-sync"><img alt="agent-sync" src="https://img.shields.io/badge/agent--sync-Apache--2.0-2563eb?style=flat-square"></a>
  <a href="https://github.com/LittlePeter52012/agent-watchdog"><img alt="agent-watchdog" src="https://img.shields.io/badge/agent--watchdog-Apache--2.0-0d9488?style=flat-square"></a>
  <a href="https://github.com/LittlePeter52012/skill-router"><img alt="skill-router" src="https://img.shields.io/badge/skill--router-MIT-d97706?style=flat-square"></a>
</p>

| What it solves | Repository | Notes |
|---|---|---|
| Series overview, unified UI spec (`DESIGN.md`) & website | [agent-toolkit](https://github.com/LittlePeter52012/agent-toolkit) | Live at [agenttools.cc](https://agenttools.cc/) |
| Keep Skills, MCP definitions, and rules in one local Hub | [Agent Hub Template](https://github.com/LittlePeter52012/agent-sync/tree/main/templates/hub) | **Private** (`agent-sync init`) |
| Sync configuration cleanly across Claude Code, Codex, Cursor, Antigravity & more | [agent-sync](https://github.com/LittlePeter52012/agent-sync) | Zero deps · dry-run first |
| CLI wakes a 2nd AI to audit requirements & return gaps per rule (passes or escalates after 2 tries) | [agent-watchdog](https://github.com/LittlePeter52012/agent-watchdog) | Zero deps · portable `SKILL.md` |
| Route 300+ synced local `SKILL.md` files in `<50ms` | [skill-router](https://github.com/LittlePeter52012/skill-router) (`skrt`) | Single Go binary · optional |

### Other open-source tools

- [wolai-mcp](https://github.com/LittlePeter52012/wolai-mcp) — MCP server for Wolai (我来) notes and databases
- [tunnel](https://github.com/LittlePeter52012/tunnel) — Smart SSH port forwarding that picks the LAN or remote host automatically (`brew install LittlePeter52012/tap/tunnel`)
- [manggo-plugin-trilingual](https://github.com/LittlePeter52012/manggo-plugin-trilingual) — Chinese–English–Russian translation & Russian stress study plugin (BYOK)
