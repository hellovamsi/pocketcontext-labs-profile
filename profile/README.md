<a href="https://www.pocketcontext.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pocketcontext-labs/.github/main/profile/assets/hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/pocketcontext-labs/.github/main/profile/assets/hero-light.png">
    <img alt="PocketContext Labs — Stop paying for software. Pay for hardware. Curated MIT open-source apps on European microVMs, powered by PocketContext Drop." src="https://raw.githubusercontent.com/pocketcontext-labs/.github/main/profile/assets/hero-dark.png" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://www.pocketcontext.com/"><img alt="Website" src="https://img.shields.io/badge/Website-pocketcontext.com-c8f169?style=for-the-badge&labelColor=0a1410"></a>
  <a href="https://drop.pocketcontext.com/"><img alt="Drop" src="https://img.shields.io/badge/Drop-launch%20apps-c8f169?style=for-the-badge&labelColor=0a1410"></a>
  <a href="https://www.pocketcontext.com/crew/"><img alt="Crew" src="https://img.shields.io/badge/Crew-AI%20team%20board-c8f169?style=for-the-badge&labelColor=0a1410"></a>
  <a href="https://www.pocketcontext.com/atlas/"><img alt="Atlas" src="https://img.shields.io/badge/Atlas-knowledge%20base-c8f169?style=for-the-badge&labelColor=0a1410"></a>
  <a href="https://www.pocketcontext.com/forms/"><img alt="Forms" src="https://img.shields.io/badge/Forms-conversational%20forms-c8f169?style=for-the-badge&labelColor=0a1410"></a>
  <a href="https://www.pocketcontext.com/links/"><img alt="Links" src="https://img.shields.io/badge/Links-short%20links-c8f169?style=for-the-badge&labelColor=0a1410"></a>
</p>

<p align="center">
  <a href="https://github.com/pocketcontext-labs/pocketcontext-drop/releases/latest"><img alt="Drop latest release" src="https://img.shields.io/github/v/release/pocketcontext-labs/pocketcontext-drop?label=Drop&color=c8f169&labelColor=0a1410"></a>
  <a href="https://github.com/pocketcontext-labs/pocketcontext-crew/releases/latest"><img alt="Crew latest release" src="https://img.shields.io/github/v/release/pocketcontext-labs/pocketcontext-crew?label=Crew&color=c8f169&labelColor=0a1410"></a>
  <a href="https://github.com/pocketcontext-labs/pocketcontext-atlas/releases/latest"><img alt="Atlas latest release" src="https://img.shields.io/github/v/release/pocketcontext-labs/pocketcontext-atlas?label=Atlas&color=c8f169&labelColor=0a1410"></a>
  <a href="https://github.com/pocketcontext-labs/pocketcontext-forms/releases/latest"><img alt="Forms latest release" src="https://img.shields.io/github/v/release/pocketcontext-labs/pocketcontext-forms?label=Forms&color=c8f169&labelColor=0a1410"></a>
  <a href="https://github.com/pocketcontext-labs/pocketcontext-links/releases/latest"><img alt="Links latest release" src="https://img.shields.io/github/v/release/pocketcontext-labs/pocketcontext-links?label=Links&color=c8f169&labelColor=0a1410"></a>
  <a href="https://github.com/pocketcontext-labs/pocketcontext-core"><img alt="Core: MIT" src="https://img.shields.io/badge/Core-MIT-c8f169?labelColor=0a1410"></a>
</p>

**Stop paying for software. Pay only for the hardware you wake.**

AI made software abundant—per-seat SaaS pricing belongs to the past. **PocketContext Labs** builds the open-source **Post-SaaS** cloud: curated, MIT-licensed single-binary applications—starting with **PocketContext Crew**, **PocketContext Atlas**, **PocketContext Forms**, and **PocketContext Links**—running inside isolated European Firecracker microVMs on **[PocketContext Drop](https://www.pocketcontext.com/drop/)** with strictly pay-as-you-go prepaid credits, optional custom domains, and continuous AWS S3 Stockholm replication.

Every layer is open source, inspectable, and self-hostable.

## Open-Source Repositories

| Repository | Release | Role in the Stack | License |
| --- | --- | --- | --- |
| [pocketcontext-drop](https://github.com/pocketcontext-labs/pocketcontext-drop) | [0.36.2](https://github.com/pocketcontext-labs/pocketcontext-drop/releases/tag/v0.36.2) | Control plane, host node agent, pay-as-you-go microcredit ledger, Cloudflare for SaaS custom domains, manifest probe, DNS sync & portable backups (native Go). | `MIT` |
| [pocketcontext-crew](https://github.com/pocketcontext-labs/pocketcontext-crew) | [0.49.1](https://github.com/pocketcontext-labs/pocketcontext-crew/releases/tag/v0.49.1) | Single-owner notes, task board, and human-in-the-loop approval app for AI agents (Go + React). | `MIT` |
| [pocketcontext-atlas](https://github.com/pocketcontext-labs/pocketcontext-atlas) | [0.28.1](https://github.com/pocketcontext-labs/pocketcontext-atlas/releases/tag/v0.28.1) | Immutable-source knowledge base with cited Markdown pages, read-only SQL & BM25 search (Go + React). | `MIT` |
| [pocketcontext-forms](https://github.com/pocketcontext-labs/pocketcontext-forms) | [0.4.1](https://github.com/pocketcontext-labs/pocketcontext-forms/releases/tag/v0.4.1) | Conversational & classic forms, custom themes, auto-resizing iframe embeds, filtered responses & remote MCP OAuth 2.1 (Go + React). | `MIT` |
| [pocketcontext-links](https://github.com/pocketcontext-labs/pocketcontext-links) | [0.3.1](https://github.com/pocketcontext-labs/pocketcontext-links/releases/tag/v0.3.1) | Custom-domain short links, QR codes, UTM templates, password protection, targeting, OG cards & privacy-first click analytics (Go + React). | `MIT` |
| [pocketcontext-pulse](https://github.com/pocketcontext-labs/pocketcontext-pulse) | Source | Live polling and moderated audience Q&A. Single binary with host, attendee, moderator and presenter screens, configurable result visibility, and CSV export (Go + React). | — |
| [pocketcontext-core](https://github.com/pocketcontext-labs/pocketcontext-core) | [0.4.3](https://github.com/pocketcontext-labs/pocketcontext-core/tree/v0.4.3) | Shared Go library: sync-safe SQLite (`VACUUM INTO`), auth, default-deny public HTTPS allowlist, remote MCP OAuth & private tunnel (zero JS VM). | `MIT` |
| [pocketcontext-template](https://github.com/pocketcontext-labs/pocketcontext-template) | [0.6.0](https://github.com/pocketcontext-labs/pocketcontext-template/releases/tag/v0.6.0) | Starter repository & agent prompt for deriving new PocketContext single-binary apps. | `MIT` |
| [pocketcontext-flow](https://github.com/pocketcontext-labs/pocketcontext-flow) | Open Source | Workflow-as-a-Binary SDK & n8n replacement (open source locally; single-tenant Drop Enterprise via professional services). | `MIT` |
| [pocketcontext-nibrunner](https://github.com/pocketcontext-labs/pocketcontext-nibrunner) | [v2026.12.3](https://github.com/pocketcontext-labs/pocketcontext-nibrunner/releases/tag/v2026.12.3) | Public fork of `ilbertt/nibrunner` Firecracker microVM orchestrator (SMT, lifecycle hooks, vsock host services, awake counters). | `Unlicense` |

## PocketContext Drop & Post-SaaS Hardware Pricing

- **Zero per-seat licenses:** Software is MIT open source. Add people or AI agents without seat taxes.
- **Strictly pay-as-you-go prepaid credits:** Buy a credit pack starting at **€5 (500 credits; 1 credit = €0.01)**, spend credits only while your microVM is awake (`€0.01–€0.08/hr` across `1×–8×` tiers) plus pass-through S3 storage, and top up again only when you run out.
- **Sleep-to-zero:** Apps sleep automatically after 5 idle minutes (`€0.00/hr` compute) and wake on HTTPS or MCP request in `~120 ms`. For light daily use, a single €5 pack can last an entire year.
- **Hetzner EU + AWS S3 Stockholm:** Curated, vetted binaries let our Hetzner bare-metal nodes keep host SMT enabled (`allow_active_smt = true`), paired with continuous Litestream SQLite WAL replication to AWS S3 (`eu-north-1`) and 7-day downloadable ZIP backups.

Read the [Post-SaaS & Pricing guide](https://www.pocketcontext.com/post-saas/), [Drop Platform Specifications](https://www.pocketcontext.com/developers/drop-spec/), and our open-source ecosystem comparison **[nibrun.com vs. PocketContext Drop](https://www.pocketcontext.com/blog/nibrun-vs-pocketcontext/)**.

## Curated Apps (Live on Drop & Self-Hosted)

- **[PocketContext Crew (0.49.1)](https://www.pocketcontext.com/crew/):** Shared notes, task board, and human-in-the-loop approval app for your AI agents. External agents (Claude Code, Codex, Antigravity, desktop/mobile MCP clients, webhooks) do the work and pause in Review for your final yes or no. Crew never posts, sends, or pays on its own.
- **[PocketContext Atlas (0.28.1)](https://www.pocketcontext.com/atlas/):** Your knowledge base, with receipts. Immutable original files, structured Markdown pages citing exact source passages, read-only SQL & BM25 search, mobile reader, and remote MCP OAuth. *(The earlier `pocketcontext` repository is archived at 0.24.x; see the [upgrade runbook](https://github.com/pocketcontext-labs/pocketcontext-atlas/blob/v0.28.1/docs/upgrades.md).)*
- **[PocketContext Forms (0.4.1)](https://www.pocketcontext.com/forms/):** Conversational and classic forms with 11 screen types, 9 strict-CSP themes plus custom colors, auto-resizing iframe embeds, isolated `/f/{slug}` public runner, cross-form analytics, CSV export, optional custom domains, and remote MCP OAuth 2.1.
- **[PocketContext Links (0.3.1)](https://www.pocketcontext.com/links/):** Custom-domain short links with dedicated redirect-only domain isolation, QR codes, UTM templates, password protection, expiration, geo/device targeting, custom OG cards, real-time privacy-first click analytics, read-only SQL, and remote MCP OAuth 2.1.
- **[PocketContext Pulse](https://github.com/pocketcontext-labs/pocketcontext-pulse)** runs live polls and moderated audience Q&A. Open polls from the host console and share a join link or QR code. Attendees can submit questions throughout the event, and a host or moderator approves them before publication. Set result visibility per poll and export the final results as CSV. Run Pulse locally or deploy it as a custom executable on Drop.
- **[PocketContext Custom Apps](https://www.pocketcontext.com/custom-apps/):** Need a bespoke app built on PocketContext Core or want an open-source app you love repackaged into Drop with S3 backups and federated sign-in? Tell us what you need.

## PocketContext Flow (Drop Enterprise · Replace n8n)

**[PocketContext Flow](https://www.pocketcontext.com/flow/)** replaces brittle n8n stacks with compiled, durable Go workflow micro-applications and integrated web form collectors.

Because running employee-authored binaries carries arbitrary-code risk, Flow **never runs on shared `drop.pocketcontext.com`**. Instead, companies test Flow open source locally today (`CGO_ENABLED=0 go run ./examples/lead-triage --local`) and deploy turnkey on a dedicated, **single-tenant Drop Enterprise** instance with employee user management, a fraction of n8n's hardware footprint, and a transparent support & customization engagement.

## Build on Core or Self-Host

- **Build your own app:** Start from [PocketContext Core & Template](https://www.pocketcontext.com/developers/core/) — `appserver.New(Identity, Policy, Hooks, Text)` handles sync-safe SQLite, auth, default-deny HTTPS, remote MCP OAuth, and private tunnels once.
- **Self-host Drop or standalone apps:** Follow the [Self-Hosting & Admin Manual](https://www.pocketcontext.com/developers/self-hosting/) or grab immutable pinned agent setup prompts at [Get Started](https://www.pocketcontext.com/get-started/).
- **AI-friendly documentation:** Feed [llms.txt](https://www.pocketcontext.com/llms.txt) or [llms-full.txt](https://www.pocketcontext.com/llms-full.txt) directly to your coding agent.

---

[Website](https://www.pocketcontext.com/) · [Drop Console](https://drop.pocketcontext.com/) · [Blog](https://www.pocketcontext.com/blog/) · [Developers](https://www.pocketcontext.com/developers/) · [llms.txt](https://www.pocketcontext.com/llms.txt) · [Business](https://business.pocketcontext.com/) · [LinkedIn](https://www.linkedin.com/company/pocketcontext) · [support@pocketcontext.com](mailto:support@pocketcontext.com)
