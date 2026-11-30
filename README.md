# Spire

> Edge Reactor building for **SoulCraft**: Cloudflare Workers, Pages, D1, R2, and KV deployment workflows with strict `$0` overage guards (`Apache-2.0`).

[![Play SoulCraft Demo](https://img.shields.io/badge/Live_Demo-SoulCraft_Sandbox-0D1330?style=for-the-badge)](https://soulcraft-sandbox.paul-foley-account.workers.dev)
[![Apache 2.0 License](https://img.shields.io/badge/License-Apache_2.0-836412?style=for-the-badge)](LICENSE)

```mermaid
flowchart LR
  S["wrangler.jsonc & strict CSP"] --> W["Workers & Pages Edge"]
  W --> B["D1 Ledger + KV + R2 Assets"]
  B --> G["$0 Free-Tier Cap & Zero Secret Leaks"]
  G --> Game["SoulCraft Command Base (Spire Lv 1 to Lv 4)"]
```

## Four-Stage Unlock Tree Inside SoulCraft

| Stage | Process Map | What Spire Verifies |
| --- | --- | --- |
| **Lv 1** | `wrangler` | Local `wrangler` checks, strict `'self'` CSP, zero wildcard CORS |
| **Lv 2** | `bindings` | Typed Workers, Pages, D1, and KV bindings plus preview URLs |
| **Lv 3** | `r2-assets` | Versioned R2 `.glb`, media kit outputs, and `.pkg` asset delivery |
| **Lv 4** | `edge-live` | Verified production deploy with `$0` overage discipline |

## Included Skills & Free-Tier Guardrails

| Path | Role |
| --- | --- |
| [skills/spire-cloudflare/SKILL.md](skills/spire-cloudflare/SKILL.md) | App-agnostic Cloudflare deployment skill for Antigravity, OpenCode, Zed, Goose, Ollama, and Claude Desktop |
| [AGENTS.md](AGENTS.md) | Secret hygiene, OAuth CLI workflow, and zero-overage guardrails |
| [SECURITY.md](SECURITY.md) | Responsible disclosure policy |

## SoulCraft Ecosystem (Open-Source Buildings -> Game)

**Spire** is one of the open-source building repositories that power [**SoulCraft**](https://soulcraft-sandbox.paul-foley-account.workers.dev) (`soulcraft.computer`):

| Building | Open-Source Repo | Role |
| --- | --- | --- |
| **Spire** *(this)* | `SoulCraft-Org/spire` | Cloudflare Workers, Pages, D1, and R2 edge reactor |
| **Tekton** | [SoulCraft-Org/tekton](https://github.com/SoulCraft-Org/tekton) | 6-app peer dispatch, Thinking Machines `Inkling`/`Tinker`, and guards |
| **Bastion** | [SoulCraft-Org/bastion](https://github.com/SoulCraft-Org/bastion) | GitHub CI standard, Quality/Speed/Consumption pages, and pinned-SHA merges |
| **Lighthouse** | [SoulCraft-Org/lighthouse](https://github.com/SoulCraft-Org/lighthouse) | Web UX budget, Astro/Starlight starters, Playwright gates, and 3D kits |
| **Pylon** | [SoulCraft-Org/pylon](https://github.com/SoulCraft-Org/pylon) | Open-weight compute catalog and `$0` spend stops |
| **Aurelius** | [SoulCraft-Org/aurelius](https://github.com/SoulCraft-Org/aurelius) | Guided advisor and upcoming orchestrator harness |

Play the instant synthetic browser preview at [`https://soulcraft-sandbox.paul-foley-account.workers.dev`](https://soulcraft-sandbox.paul-foley-account.workers.dev) or follow [SoulCraft Install](https://soulcraft.computer/shop/) for the local macOS game installer (`$99` one-time).
