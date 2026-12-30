<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/opensecond/opensecond/main/assets/brand/opensecond-lockup-on-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/opensecond/opensecond/main/assets/brand/opensecond-lockup-on-light.svg">
    <img alt="OpenSecond" src="https://raw.githubusercontent.com/opensecond/opensecond/main/assets/brand/opensecond-lockup-on-light.svg" width="360">
  </picture>
</p>

<p align="center">
  <strong>Self-hosted personal AI assistant &amp; open Rust primitives for agent cognition, memory, runtime, and connectors.</strong>
</p>

<p align="center">
  <a href="https://opensecond.ai">Website</a> ·
  <a href="https://opensecond.ai/docs/">Docs</a> ·
  <a href="https://opensecond.github.io/">Architecture Explainers</a> ·
  <a href="https://opensecond.ai/download/">Download</a>
</p>

---

**OpenSecond** is a personal AI assistant you run on your own hardware, built on a modular stack of standalone Rust workspaces. Every foundation crate is designed with a zero-I/O core, strict lints (`unsafe_code = "deny"`, `missing_docs = "warn"`), architectural decision records, runnable walkthroughs, and illustrated first-principles explainers—so you can use the full assistant or embed any building block independently.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/opensecond/.github/main/assets/diagrams/dark/ecosystem.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/opensecond/.github/main/assets/diagrams/light/ecosystem.png">
    <img alt="OpenSecond Ecosystem Architecture (LikeC4)" src="https://raw.githubusercontent.com/opensecond/.github/main/assets/diagrams/light/ecosystem.png" width="100%">
  </picture>
</p>

<sub>Diagram modeled in <a href="https://github.com/opensecond/.github/tree/main/diagrams">LikeC4 (<code>diagrams/*.c4</code>)</a>. Run <code>npx likec4 start diagrams</code> locally for the interactive zoomable view.</sub>

## Product & Tools

| Repository | What it is | License |
| --- | --- | --- |
| [**`opensecond/opensecond`**](https://github.com/opensecond/opensecond) | Main monorepo: microkernel Rust server (6-crate internal DAG, zero in-tree `plugins/`, drop-in `~/.opensecond/extensions/` runtime loader + loopback MCP tool wiring) & runner, Desktop app (Electron + React/TypeScript), Mobile app, Browser extension, CLI, shared `@opensecond/*` client packages, and Nix flake. | PolyForm Noncommercial 1.0.0 |
| [**`opensecond/memory`**](https://github.com/opensecond/memory) | Standalone local-first AI agent memory & MCP server (`stdio` + Streamable HTTP) and CLI built on `opensecond/cognition` + SQLite (WAL + FTS5) with a pluggable 5-slot `MemoryPipeline`. Drop into Claude Code, Cursor, T3 Code, Zed, Codex, or Antigravity in 30 seconds. | MIT OR Apache-2.0 |
| [**`opensecond/extensions`**](https://github.com/opensecond/extensions) | Official vertical extensions (`extensions/<name>/{client,server}/`) housing 19 framework-neutral client extensions (19/19 Desktop & Mobile parity) and 26 Rust microkernel server plugins. | PolyForm Noncommercial 1.0.0 |
| [**`opensecond/homebrew-tap`**](https://github.com/opensecond/homebrew-tap) | Official Homebrew formulae for OpenSecond CLI tools (`brew install opensecond/tap/opensecond-memory`). | MIT OR Apache-2.0 |

## Open Rust Foundations

All three foundation workspaces are dual-licensed under **MIT OR Apache-2.0** and can be embedded independently in any Rust project:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/opensecond/.github/main/assets/diagrams/dark/foundations.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/opensecond/.github/main/assets/diagrams/light/foundations.png">
    <img alt="OpenSecond Open Rust Foundations (37 Live Crates, LikeC4)" src="https://raw.githubusercontent.com/opensecond/.github/main/assets/diagrams/light/foundations.png" width="100%">
  </picture>
</p>

### [`opensecond/cognition`](https://github.com/opensecond/cognition) — *The Cognition Layer (9 live crates)*
Zero-I/O cognitive and knowledge primitives, most with optional `sqlite` and `mcp` features ([illustrated explainers](https://opensecond.github.io/cognition/)):
- **`opensecond-mnemonic`** — Concept graph memory & FSRS-5 DSR active recall
- **`opensecond-ground`** — Entity, relation, predicate (`EDC`), and UTC temporal grounding
- **`opensecond-revision`** — Bi-temporal AGM belief revision, epistemic entrenchment, and Doyle TMS cascades
- **`opensecond-compact`** — Observation masking, epistemic pruning, IB knapsack selection, and MemGPT disk paging
- **`opensecond-wake`** — 3-tier salience cascade, Value of Computation gating, and leaky integrate-and-fire coalescing
- **`opensecond-focus`** — Discourse focus stack, Sticky-CRP routing, ACT-R activation, and MCKP context packing
- **`opensecond-perceive`** — Sans-I/O bilingual perception with constrained GBNF grammar export and logprob calibration
- **`opensecond-route`** — 5-stage DIFC trust-lattice routing kernel with split-conformal abstention
- **`opensecond-scope`** — Space-rooted conversation Scope tree, typed links, and budgeted boot context packing

### [`opensecond/runtime`](https://github.com/opensecond/runtime) — *The Systems & Trust Layer (15 live crates)*
Zero-I/O identity, authority, durability, and infrastructure primitives ([illustrated explainers](https://opensecond.github.io/runtime/)):
- **Identity & Access:** `opensecond-runtime-identity` (Ed25519 self-certifying IDs), `opensecond-capability` (monotonic grants & spend caps), `opensecond-rebac` (Zanzibar ReBAC + Zookie), `opensecond-vault` (`XChaCha20-Poly1305` + `Argon2id` secret vault & broker)
- **Execution & Coordination:** `opensecond-durable` (fenced leases, checkpoints, outbox), `opensecond-fleet` (Phi Accrual liveness & placement), `opensecond-agent-turn` (multi-agent turn routing & lanes), `opensecond-compute` (space-scoped compute routing & failover), `opensecond-supervise` (fenced work contracts & budget slicing)
- **Host, Media & Protocol Codecs:** `opensecond-install` (declarative host lifecycle), `opensecond-provisioner` (hardened cloud-init & VPS rollback), `opensecond-screen` (live-screen policy & WebRTC signaling), `opensecond-model-gateway` (Anthropic ↔ OpenAI wire/SSE translator & probing), `opensecond-push` (APNs/FCM codecs & credential redaction), `opensecond-mcp-client` (Streamable HTTP MCP JSON-RPC 2.0 client)

### [`opensecond/connectors`](https://github.com/opensecond/connectors) — *The Integration Layer (13 live crates)*
Modular connector contracts and hybrid push-hint + cursor-pull ingestion ([illustrated explainers](https://opensecond.github.io/connectors/)):
- **Core & Storage:** `opensecond-connector-core`, `opensecond-connector-runtime` (Tokio engine with lease fencing & dedupe), `opensecond-connector-sqlite`, `opensecond-connector-postgres`, `opensecond-connector-oauth` (PKCE + AES-256-GCM token lifecycle)
- **Adapters:** GitHub, Gmail, Google Calendar, Google Drive, Outlook (Microsoft Graph), Slack, IMAP/SMTP, and Streamable HTTP MCP

## Architecture & Research

- [**`opensecond/opensecond.github.io`**](https://github.com/opensecond/opensecond.github.io) — Illustrated deep-dives, mathematical walkthroughs, the public [World Memory Eval Scoreboard](https://opensecond.github.io/eval/), and the shared [glossary](https://opensecond.github.io/glossary/) covering Cognition, Runtime, and Connectors at **[opensecond.github.io](https://opensecond.github.io/)**.
- [**Documentation & ADRs**](https://opensecond.ai/docs/) — Installation, CLI usage, architecture guides, API reference, and decision records at **[opensecond.ai/docs](https://opensecond.ai/docs/)**.

## Quick Start

**Add local-first agent memory to your AI coding tool in 30 seconds** ([`opensecond/memory`](https://github.com/opensecond/memory)):

```bash
# Homebrew (macOS & Linux)
brew install opensecond/tap/opensecond-memory

# Or run zero-install with npx
npx -y @opensecond/memory mcp --space personal
```

**Run the self-hosted OpenSecond server** ([`opensecond/opensecond`](https://github.com/opensecond/opensecond)):

```bash
# With Nix
nix run github:opensecond/opensecond#opensecond-server

# Or build from source — see https://opensecond.ai/docs/getting-started/
```

## Licensing

- **Foundation workspaces & standalone tools** (`cognition`, `runtime`, `connectors`, `memory`, `opensecond.github.io`) are dual-licensed under **MIT or Apache-2.0**.
- **The OpenSecond application & official extensions** (`opensecond`, `extensions`) are source-available under the **PolyForm Noncommercial License 1.0.0**—free for personal and non-commercial use. For commercial licensing, contact [hello@opensecond.ai](mailto:hello@opensecond.ai) or visit [opensecond.ai](https://opensecond.ai).
