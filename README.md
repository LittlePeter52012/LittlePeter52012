### Hi there

I build small, local-first tools for developers running multiple AI coding agents side by side.

**AI subscriptions & API relay** — if you need one, see [shop.slavastation.com](https://shop.slavastation.com/?lang=en).

> 有需要 AI 订阅或 API 中转的朋友，可以看看 [Slava AI 算力站](https://shop.slavastation.com/?lang=zh)。
>
> Подписки на ИИ-сервисы и доступ к API через прокси: [Slava AI](https://shop.slavastation.com/?lang=ru).

---

## Local-First Agent Toolkit

*Configure once. Work across agents. Stay in control.* · **[Official Website ↗](https://littlepeter52012.github.io/)**

Create your private **Agent Hub** with `agent-sync init`, share your setup across coding agents with [agent-sync](https://github.com/LittlePeter52012/agent-sync), and let [agent-watchdog](https://github.com/LittlePeter52012/agent-watchdog) wake your reviewer when work finishes or needs attention. Optional companion: [skill-router](https://github.com/LittlePeter52012/skill-router) routes 300+ local Skills in `<50ms`.

<p align="center">
  <img alt="Local-First Agent Toolkit: Private Agent Hub, agent-sync, agent-watchdog, and optional skill-router" src="assets/toolkit-series-en.png" width="100%">
</p>

| What I want to solve | Tool | Visibility |
|---|---|---|
| Define my shared Skills, MCP servers, and rules in one local place | [Agent Hub Template](https://github.com/LittlePeter52012/agent-sync/tree/main/templates/hub) (`agent-sync init`) | **Private** (on your machine) |
| Sync configuration cleanly across Claude Code, Codex, Cursor, Antigravity & more | [agent-sync](https://github.com/LittlePeter52012/agent-sync) | Open Source · zero deps |
| Supervise long-running agents & wake reviewers when idle (queues when a draft is detected) | [agent-watchdog](https://github.com/LittlePeter52012/agent-watchdog) | Open Source · zero deps |
| Find the right Skill across hundreds of local `SKILL.md` files in `<50ms` | [skill-router](https://github.com/LittlePeter52012/skill-router) (`skrt`) | Open Source · optional |

> **Your configuration always stays yours.** Public repositories ship only generic tools and starter templates; your Hub stays private on your machine and credentials stay in each product's own auth store.

### Other open-source tools

- [wolai-mcp](https://github.com/LittlePeter52012/wolai-mcp) — MCP server for Wolai (我来) notes and databases
- [tunnel](https://github.com/LittlePeter52012/tunnel) — SSH port forwarding that picks the LAN or remote host for you (`brew install LittlePeter52012/tap/tunnel`)
