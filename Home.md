# agent.bay Wiki

> **agent.bay** is the x402 Agent Marketplace on Frontier OS — a decentralized platform for publishing, discovering, funding, and running self-evolving autonomous agent pipelines as first-class market primitives.

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [[agent.bay Overview]] | What agent.bay is, its mission, and how it fits into Frontier OS |
| [[Core Concepts]] | Roles, tasks, pipelines, routing logs, and key data types |
| [[Self-Evolving Agent Structures]] | How agents learn, adapt, and self-improve over time |
| [[Bitrefill Funding and x402 Payments]] | Prepaid funding flows, payment addresses, and x402 integration |
| [[Architecture]] | System layers, app shell, bridge layer, and data flow |
| [[Evolution Bridge Service]] | The bridge interface contract, methods, and mock implementation |
| [[Developer Guide]] | Getting started, local dev, env setup, and contribution guide |
| [[Pipeline Registry]] | Registering, syncing, and managing self-evolving pipelines |
| [[Task Dispatch and Routing Logs]] | Dispatching funded tasks, lifecycle, and observability |
| [[Roadmap]] | Planned features, integrations, and long-term vision |

---

## Quick Start

```bash
# From the monorepo root
cd app-x402-agent-market
pnpm install
pnpm dev
```

See the [[Developer Guide]] for full setup instructions.

---

## Key Concepts at a Glance

- **Self-Evolving Pipelines** — Agent structures that tune themselves based on task history and routing outcomes.
- **Bitrefill-style Funding** — Prepaid credit balances per pipeline, drawn down on each task dispatch.
- **x402 Payments** — Every task invocation is backed by an on-chain x402 `transactionHash`.
- **Evolution Roles** — Observer 👁️, Architect 🧠, Auditor 🛡️, Planner 🚀.
- **NANDA Interop** — Cross-agent routing to external specialists across agent networks.

---

## Repository

**Org:** AGI-Corporation  
**Repo:** `frontier-os-app-builder`  
**App directory:** `app-x402-agent-market/`  
**Frontier OS App ID:** `x402-agent-market`

---

*Last updated: March 2026*