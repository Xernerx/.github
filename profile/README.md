<!-- @format -->

<p align="center">
  <img src="https://www.xernerx.com/banner.png" alt="Xernerx Studios Banner" width="100%" />
</p>

<h1 align="center">Xernerx Studios</h1>

<p align="center">
  <b>Enterprise-grade infrastructure, modular Discord frameworks, and modern full-stack web &amp; desktop applications.</b>
</p>

<p align="center">
  <a href="https://xernerx.com"><img src="https://img.shields.io/badge/Website-xernerx.com-5865F2?style=for-the-badge" alt="Website" /></a>
  <a href="https://app.xernerx.com"><img src="https://img.shields.io/badge/App-app.xernerx.com-5865F2?style=for-the-badge" alt="App" /></a>
  <a href="https://docs.xernerx.com"><img src="https://img.shields.io/badge/Docs-docs.xernerx.com-informational?style=for-the-badge" alt="Documentation" /></a>
  <a href="https://portal.xernerx.com"><img src="https://img.shields.io/badge/Portal-portal.xernerx.com-success?style=for-the-badge" alt="Developer Portal" /></a>
  <a href="https://github.com/Xernerx/.github/blob/main/BRAND.md"><img src="https://img.shields.io/badge/Brand_Kit-BRAND.md-8b7cf6?style=for-the-badge" alt="Official Brand & Press Kit" /></a>
  <a href="https://xernerx.com/discord"><img src="https://img.shields.io/badge/Discord-Join_Server-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
</p>

<p align="center">
  <img src="https://api.xernerx.com/v1/status/badge.svg" alt="Xernerx Platform Status" />
</p>

---

## 🌐 The Xernerx Suite Ecosystem

**Xernerx Studios** builds an interconnected ecosystem of web platforms, desktop clients, verified Discord applications, and open-source TypeScript developer toolkits:

| Platform                | URL                                                      | Description                                                                                                                             |
| :---------------------- | :------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| **Xernerx Home**        | [`xernerx.com`](https://xernerx.com)                     | Official showcase, applications catalog, legal & security governance, and [Desktop Client download](https://xernerx.com/download).      |
| **Xernerx App**         | [`app.xernerx.com`](https://app.xernerx.com)             | Unified dashboard, bot & server directory explorer, Virtue leveling & YourApps forms studios, leaderboards, and live `/overlay`.        |
| **Account Hub**         | [`account.xernerx.com`](https://account.xernerx.com)     | Identity & privacy settings (`public` / `limited` / `private`), OAuth connections, QR sign-in, and billing history.                     |
| **Developer Portal**    | [`portal.xernerx.com`](https://portal.xernerx.com)       | Team organizations, bot publishing, slash command synchronization, API tokens, and signed HMAC-SHA256 webhooks.                         |
| **Documentation**       | [`docs.xernerx.com`](https://docs.xernerx.com)           | Interactive REST API v1 playground, WebSocket RPC gateway specs, CDN streaming guides, and TypeDoc package references.                  |
| **Store**               | [`store.xernerx.com`](https://store.xernerx.com)         | Subscriptions, Virtue Server Boosts, Personal XP Boosts, cosmetic profile themes, and gifting.                                          |
| **Info & Support Hub**  | [`info.xernerx.com`](https://info.xernerx.com)           | Public roadmap, feature suggestions, bug tracker, interactive FAQ, live status telemetry, and release changelogs.                       |
| **Xernerx CDN**         | [`cdn.xernerx.com`](https://cdn.xernerx.com)             | Private & public media storage pipeline (`public` / `limited` / `private`) with `/raw/[id]` streaming.                                  |
| **Xernerx Haste**       | [`haste.xernerx.com`](https://haste.xernerx.com)         | First-party Hastebin-compatible code pastebin with syntax highlighting, TTL expirations, and `/raw/[id]` streaming.                     |
| **Xernerx Blog**        | [`blog.xernerx.com`](https://blog.xernerx.com)           | Official engineering deep-dives, security advisories, product announcements, and `/rss.xml` feed.                                       |
| **Xernerx Translate**   | [`translate.xernerx.com`](https://translate.xernerx.com) | Self-hosted neural machine translation workspace & API (`/api`) supporting 200+ languages via LibreTranslate & Meta NLLB-200.           |
| **Xernerx Pulse**       | [`pulse.xernerx.com`](https://pulse.xernerx.com)         | Local-first Wake-on-LAN, interactive multi-site device mesh, and cross-platform remote power orchestration (Desktop, Mobile, Headless). |
| **Xernerx Panel**       | [`panel.xernerx.com`](https://panel.xernerx.com)         | Staff multi-server Docker & Compose control plane communicating with Wings VPS daemons (`Xernerx/hosting`) over HMAC-signed WebSockets. |
| **Xernerx Hosting**     | [`hosting.xernerx.com`](https://hosting.xernerx.com)     | Internal infrastructure console for Easypanel cluster nodes, Vercel deployments, Web SSH operations, and centralized service error logs. |
| **Xernerx Admin**       | [`admin.xernerx.com`](https://admin.xernerx.com)         | Internal RBAC governance console for users, bots, servers, store catalog, translations, giveaways, announcements, and audit logs.       |
| **Xernerx API Gateway** | [`api.xernerx.com`](https://api.xernerx.com)             | Central REST (`/v1/*`, `/secure/*`) & WebSocket RPC backend gateway, embeddable widgets, and webhook dispatcher.                        |

---

## 📦 Open-Source TypeScript SDKs & Bot Framework (`Apache-2.0`)

All public developer packages published by **Xernerx Studios** on npm are open-source under the **[Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0)**:

| Package                                                                                      | Repository                                                                                  | Documentation                                                        | Description                                                                                                                                |
| :------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ | :------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| **[`xernerx`](https://www.npmjs.com/package/xernerx)**                                       | [`Xernerx/xernerx`](https://github.com/Xernerx/xernerx)                                     | [Docs](https://docs.xernerx.com/packages/xernerx)                    | All-in-one Xernerx Suite SDK, CLI (`xernerx` & `create-xernerx-app`), and Discord Bot Framework meta-package.                              |
| **[`@xernerx/framework`](https://www.npmjs.com/package/@xernerx/framework)**                 | [`Xernerx/xernerx-framework`](https://github.com/Xernerx/xernerx-framework)                 | [Docs](https://docs.xernerx.com/packages/@xernerx/framework)         | Modular class-based Discord.js framework (`XernerxClient`, `XernerxShardClient`, builders, handlers, validators, `XernerxUser`).           |
| **[`@xernerx/commands`](https://www.npmjs.com/package/@xernerx/commands)**                   | [`Xernerx/xernerx-commands`](https://github.com/Xernerx/xernerx-commands)                   | [Docs](https://docs.xernerx.com/packages/@xernerx/commands)          | Developer diagnostic commands (`xc!`) & Slash/Context/Message Commands REST API synchronization SDK (`XernerxCommands`, `CommandsClient`). |
| **[`@xernerx/extension-builder`](https://www.npmjs.com/package/@xernerx/extension-builder)** | [`Xernerx/xernerx-extension-builder`](https://github.com/Xernerx/xernerx-extension-builder) | [Docs](https://docs.xernerx.com/packages/@xernerx/extension-builder) | Official base `ExtensionBuilder` class and lifecycle contract (`main`, `defer`) for `@xernerx/framework` extensions.                       |
| **[`@xernerx/hooks`](https://www.npmjs.com/package/@xernerx/hooks)**                         | [`Xernerx/xernerx-hooks`](https://github.com/Xernerx/xernerx-hooks)                         | [Docs](https://docs.xernerx.com/packages/@xernerx/hooks)             | HMAC-SHA256 webhook receiver (`X-Xernerx-Signature`) & zero-database engagement cache (`voted`, `reviewed`, `tipped`) with REST fallback.  |
| **[`@xernerx/stats`](https://www.npmjs.com/package/@xernerx/stats)**                         | [`Xernerx/xernerx-stats`](https://github.com/Xernerx/xernerx-stats)                         | [Docs](https://docs.xernerx.com/packages/@xernerx/stats)             | Automated Discord bot telemetry extension, shard aggregator, and Stats REST API SDK (`XernerxStats`, `StatsClient`).                       |
| **[`@xernerx/terminal`](https://www.npmjs.com/package/@xernerx/terminal)**                   | [`Xernerx/xernerx-terminal`](https://github.com/Xernerx/xernerx-terminal)                   | [Docs](https://docs.xernerx.com/packages/@xernerx/terminal)          | Scoped CLI logger, structured ANSI formatter, and interactive TTY spinner (`Terminal`, `terminal`, `Spinner`).                             |
| **[`@xernerx/websocket`](https://www.npmjs.com/package/@xernerx/websocket)**                 | [`Xernerx/xernerx-websocket`](https://github.com/Xernerx/xernerx-websocket)                 | [Docs](https://docs.xernerx.com/packages/@xernerx/websocket)         | Promise-based real-time bidirectional JSON-RPC client for the Xernerx WebSocket Gateway (`XernerxWebsocket`).                              |

> Also see our official TypeDoc documentation registry ([`Xernerx/docs`](https://github.com/Xernerx/docs)) and Discord bot starter templates ([`Xernerx/examples`](https://github.com/Xernerx/examples)).

---

## 🤖 Official Discord Bots

- **[Virtue](https://app.xernerx.com/bots/virtue)** — Next-generation global & per-server Discord leveling bot featuring Text & Voice XP progression, Dynamic Hoist Roles, `/boost` multipliers, automated cycle resets (`daily`, `weekly`, `monthly`), and customizable `/level` rank cards.
- **[YourApps](https://app.xernerx.com/bots/yourapps)** — Discord-native forms, staff recruitment, and community applications bot featuring 13-type Modals V2 & conditional web forms, resumable drafts, auto-synced Components V2 Apply panels, consensus voting, private interview rooms, and automated role & archive workflows.
- **[To-Do List Bot](https://app.xernerx.com/bots/todo)** — Collaborative personal & server task boards directly inside Discord.
- **[Metamorphosis](https://app.xernerx.com/bots/metamorphosis)** — Real-time multilingual Discord translation bot supporting on-demand translation, Bridge Channels, and ephemeral in-memory text processing across 200+ languages.
- **[Zodiac & Zodiac Stats](https://app.xernerx.com/bots/zodiac)** — Daily horoscopes, astrological profiles, compatibility insights, and dedicated guild/shard telemetry sidecar.
- **[Xernerx App & Xernerx Bot](https://app.xernerx.com)** — Official ecosystem support ticket intake, live documentation lookup, status telemetry, and bot/server directory synchronization daemons.

---

## ⚖️ Licensing, Security & Governance

Xernerx Studios operates a transparent **two-tier licensing model**:

1. **Tier 1 — [Xernerx Studios Proprietary & SaaS License v1.2](https://xernerx.com/license):** Governs the Xernerx Suite web applications (all 15 `*.xernerx.com` apps including Xernerx Translate, Xernerx Hosting, and Xernerx Panel), **Xernerx Pulse** ([`Xernerx/pulse`](https://github.com/Xernerx/pulse) — Cloud, Relay, Desktop, Mobile & Headless clients), backend gateways, the Xernerx Hosting Node Daemon (`Xernerx/hosting` — Wings), the Xernerx Desktop and Mobile Clients, official hosted Discord bots and services (`Virtue`, `YourApps`, `To-Do List Bot`, `Metamorphosis`, `Zodiac`, `Zodiac Stats`, `Xernerx App`, `Xernerx Bot`), canonical documentation (`Xernerx/docs`), starter examples (`Xernerx/examples`), and organization governance (`Xernerx/.github`).
2. **Tier 2 — [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0):** Governs all 8 standalone public open-source npm SDKs (`xernerx`, `@xernerx/framework`, `@xernerx/commands`, `@xernerx/extension-builder`, `@xernerx/hooks`, `@xernerx/stats`, `@xernerx/terminal`, and `@xernerx/websocket`).

- 🎨 **Official Brand & Press Kit:** [github.com/Xernerx/.github/blob/main/BRAND.md](https://github.com/Xernerx/.github/blob/main/BRAND.md) ([`brand.json`](https://www.xernerx.com/brand.json))
- 🔒 **Security Policy & Responsible Disclosure:** [xernerx.com/security](https://xernerx.com/security) (`security@xernerx.com`)
- 📜 **Legal Policies:** [License Overview](https://xernerx.com/license) • [Terms of Service](https://xernerx.com/terms) • [Privacy Policy](https://xernerx.com/privacy) • [Cookie Policy](https://xernerx.com/cookies) • [Internal Developer Policy](https://xernerx.com/developer-policy)
