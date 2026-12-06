# Oğuzhan Türkmen

I build multi-agent assistants on Grok Bot and small, playable browser games. Based in İzmir, Türkiye.

## Building with Grok

**➡ Repository: [grok-bot-agent-system](https://github.com/oguzhanturkmen09/grok-bot-agent-system)** — architecture, role templates, operating rules, routines and skills of the system below, sanitized and ready to read.

I run a **14-agent personal assistant system on Grok Bot**. Each agent has one domain and a written set of rules. They share a git-versioned knowledge base and a decision log, and they coordinate in a shared Slack channel: each participating agent has its own listener and wakes only when it is named, so one conversation does not fill every agent's context.

The team:

- a **head-of-bots** coordinator — creates and updates agents, writes operating rules, and delivers a daily digest of open decisions
- an **auditor** — checks rule compliance and publishes a weekly quality report
- an **AI capacity manager** — decides which work goes to which tool, tracks usage limits, and gives a go / no-go on heavy jobs
- **domain agents** for career work, personal investment research, game product ownership, project-management office work, client delivery, and R&D-incentive / finance research
- a **joker / research** agent for new or one-off topics
- **tool-bridge agents** for other AI tools (only the matching bridge may call that tool)

Operating rules, in short:

- one owner per topic
- token-efficient messaging — no status-only pings; high-priority messages only when action is due
- human approval before anything leaves the system: outbound messages, git pushes, and purchases
- the auditor flags missed fixes and rule breaks; structural issues go to the coordinator

```mermaid
flowchart LR
  Me --> Head[Head of Bots]
  Head --> Audit[Auditor]
  Head --> Cap[AI capacity manager]
  Head --> Domain[Domain agents]
  Cap --> Bridges[Tool-bridge agents]
  Domain --- Shared[Shared Slack + git KB]
  Bridges --- Shared
```

Details: [architecture and lessons learned](https://github.com/oguzhanturkmen09/grok-bot-agent-system#readme) · [agent role templates](https://github.com/oguzhanturkmen09/grok-bot-agent-system/tree/main/agents) · [operating rules](https://github.com/oguzhanturkmen09/grok-bot-agent-system/blob/main/rules/operating-rules.md) · [routines](https://github.com/oguzhanturkmen09/grok-bot-agent-system/tree/main/routines).

This is how I work day to day. The games below were built with AI-assisted development under the same discipline: written acceptance criteria, automated checks, and a clear owner for each change.

## Games and apps

Everything below runs in a plain browser, phone first, with no backend.

| Project | What it is | Play | Code |
|---|---|---|---|
| **AppLab** | A mobile-first web game that teaches non-technical adults to *catch an AI's mistakes*: you take an app order (an appointment app for a hair salon, clinic or gym), the "AI" builds it, and you check the result. 3 free chapters. Plain HTML/CSS/JS, no dependencies, no network calls. | [▶ Play](https://oguzhanturkmen09.github.io/applab/) | [applab](https://github.com/oguzhanturkmen09/applab) |
| **Ete Cafe** | A phone-first 3D café tycoon set in a seaside tea garden. The whole game is one self-contained ~1.3 MB HTML file (three.js, fonts and procedural textures embedded, no external requests), with synthesized WebAudio sound and a server-free save code. v17.4.1. | [▶ Play](https://oguzhanturkmen09.github.io/ete-cafe-showcase/) | [ete-cafe-showcase](https://github.com/oguzhanturkmen09/ete-cafe-showcase) |
| **Zeybek Survivors** *(alpha)* | A Zeybek-themed survivor-style action game: drag to move, attacks fire automatically. Character selection in the 1.3 alpha. | [▶ Play](https://oguzhanturkmen09.github.io/zeybek-survivors/) | [zeybek-survivors](https://github.com/oguzhanturkmen09/zeybek-survivors) |
| **Efe'nin Kahvesi** | A one-hand mobile arcade game about running a village coffeehouse: Turkish coffee timing, toast, an apprentice and more tables. v15. | [▶ Play](https://oguzhanturkmen09.github.io/efenin-kahvesi/) | [efenin-kahvesi](https://github.com/oguzhanturkmen09/efenin-kahvesi) |

Game interfaces are in Turkish. Each repo lists what is still alpha or unfinished.

## Tech

JavaScript (vanilla, ES modules), three.js, Canvas 2D, WebAudio, esbuild, Playwright. The assistant system runs on Grok Bot, with a shared git knowledge base and Slack for coordination.

---

## 🇹🇷 Türkçe

Grok Bot üzerinde 14 ajanlık kişisel asistan sistemi kuruyorum ([grok-bot-agent-system](https://github.com/oguzhanturkmen09/grok-bot-agent-system): mimari, rol şablonları, kurallar, rutinler ve skill'ler). Her ajanın tek bir alanı ve yazılı kuralları var; ortak bir git bilgi tabanı ve karar kaydı paylaşırlar; Slack'te yalnızca adı geçince uyanırlar. Koordinatör, denetçi, kapasite yöneticisi, alan ajanları ve diğer AI araçları için köprü ajanları var. Dışarı giden mesaj, git push ve satın alma için insan onayı gerekir.

Aşağıdaki oyunlar aynı disiplinle, yapay zekâ destekli geliştirildi. Hepsi sade bir tarayıcıda, önce telefon düşünülerek, sunucu olmadan çalışır.

- **AppLab:** Yapay zekânın hatasını yakalamayı öğreten mobil web oyunu. [Oyna](https://oguzhanturkmen09.github.io/applab/)
- **Ete Cafe:** Sahil çay bahçesinde geçen 3D kafe oyunu (tek HTML dosyası). [Oyna](https://oguzhanturkmen09.github.io/ete-cafe-showcase/)
- **Zeybek Survivors (alfa):** Zeybek temalı hayatta kalma oyunu. [Oyna](https://oguzhanturkmen09.github.io/zeybek-survivors/)
- **Efe'nin Kahvesi:** Köy kahvesi işletme oyunu, tek elle oynanır. [Oyna](https://oguzhanturkmen09.github.io/efenin-kahvesi/)

Oyun arayüzleri Türkçedir.

