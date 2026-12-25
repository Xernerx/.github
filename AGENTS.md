<!-- @format -->

# `.github` (`Xernerx/.github`) — Agent Guidelines (`AGENTS.md`)

## 🧭 Overview

`d:\Xernerx Studios\.github` (`github.com/Xernerx/.github`) is the **GitHub Organization profile and community health repository** for **Xernerx Studios**. All repositories in the `Xernerx` organization (`suite`, `pulse`, `hosting`, `Virtue`, `YourApps`, `docs`, `examples`, `xernerx`, `xernerx-framework`, `xernerx-commands`, `xernerx-extension-builder`, `xernerx-hooks`, `xernerx-stats`, `xernerx-terminal`, `xernerx-websocket`) inherit their default community standards and issue/PR templates from this repository.

## 🗂️ Canonical Files

- [`profile/README.md`](./profile/README.md): Public organization profile rendered on `github.com/Xernerx`.
- [`BRAND.md`](./BRAND.md) & [`brand/`](./brand): Official Xernerx Brand & Press Kit (typography specs for **Fredoka** & **Cascadia Code**, 27-color palette & surface tokens, SVG/PNG/ICO logos, icons, banners, standalone app (`Xernerx Pulse`), bot & SDK package media kits, and [`brand/brand.json`](./brand/brand.json)).
- [`README.md`](./README.md): Repository overview and GitHub UI surface map.
- [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md): Inherited Contributor Covenant v2.1 Code of Conduct.
- [`CONTRIBUTING.md`](./CONTRIBUTING.md): Inherited contribution guide covering both Tier 1 (`Xernerx Proprietary & SaaS License v1.1`) and Tier 2 (`Apache-2.0` open-source SDKs).
- [`SECURITY.md`](./SECURITY.md): Inherited security policy, supported versions table, and vulnerability disclosure guidelines (`security@xernerx.com` / `xernerx.com/security`).
- [`SUPPORT.md`](./SUPPORT.md): Inherited support routing banner for New Issue / PR views.
- [`FUNDING.yml`](./FUNDING.yml): Organization sponsor links (`store.xernerx.com`, `xernerx.com`).
- [`PULL_REQUEST_TEMPLATE.md`](./PULL_REQUEST_TEMPLATE.md) & [`ISSUE_TEMPLATE/`](./ISSUE_TEMPLATE): Default PR checklist and YAML issue forms (`bug_report.yml`, `feature_request.yml`, `config.yml`).
- [`LICENSE`](./LICENSE): `Xernerx Studios Proprietary & SaaS License v1.1`.

## ⚠️ Important Rules

1. **No Shadowing in Sibling Repositories:** Do not create duplicate `SECURITY.md`, `CODE_OF_CONDUCT.md`, or `CONTRIBUTING.md` files inside `../apps/*`, `../services/*`, `../packages/*`, `../docs`, or `../examples`. Keep them centralized here so GitHub inherits them across all repositories.
2. **Keep Synced with `apps/suite/apps/www` Policy Pages:** Whenever updating ecosystem apps, SDK packages, bots, licensing, or security policies here, ensure `../apps/suite/apps/www/src/app/{terms,privacy,cookies,security,license,developer-policy}/page.tsx` and `../apps/suite/packages/lib/src/dictionaries/en-GB.json` remain 100% aligned.
