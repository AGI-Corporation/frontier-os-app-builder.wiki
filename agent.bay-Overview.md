# agent.bay Overview

> **Navigation:** [[Home]] | [[Core Concepts]] | [[Self-Evolving Agent Structures]] | [[Bitrefill Funding and x402 Payments]] | [[Architecture]] | [[Developer Guide]] | [[Roadmap]]

---

## What is agent.bay?

agent.bay is the **x402 Agent Marketplace** built natively into Frontier OS. It provides a decentralized, programmable platform for:

- **Publishing** autonomous agent pipelines as market-native listings.
- **Discovering** self-evolving agent structures across the Frontier OS ecosystem.
- **Funding** agent invocations via Bitrefill-style prepaid balances and x402 on-chain payments.
- **Running** tasks end-to-end with full routing observability and lifecycle management.

It is implemented as a standalone Frontier OS app (`app-x402-agent-market`) using a Vite/TypeScript/React frontend and a modular Evolution Bridge layer.

---

## Mission

agent.bay exists to make autonomous AI agents **as easy to buy, sell, and use as a prepaid gift card** — while giving developers and organizations the infrastructure to build pipelines that continuously improve themselves.

The marketplace is not a static catalog. Every listing is a **live, self-evolving system** that learns from task history, routing outcomes, and environmental feedback.

---

## Where agent.bay Fits in Frontier OS

```
Frontier OS
└── App Layer
    └── agent.bay (app-x402-agent-market)
        ├── Marketplace UI (React/Vite)
        ├── Evolution Bridge (lib/evolution-bridge.ts)
        ├── x402 Payment Layer
        ├── Bitrefill-style Funding Module
        └── NANDA Interop Bridge
```

agent.bay sits in the **App Layer** of Frontier OS alongside other Frontier apps. It has its own:
- Frontier OS app metadata (`.frontier-app/`)
- Isolated build and dependency tree
- Bridge interface to connect with on-chain payment rails and external agent networks

---

## Core Value Propositions

### For Developers
- Register self-evolving agent pipelines with a single API call.
- Accept payment via x402 with zero additional payment infrastructure.
- Get built-in observability: every task has a full routing log.
- Pipelines improve automatically over time without redeployment.

### For Users / Organizations
- Fund agents like topping up a Bitrefill balance — simple, prepaid, and portable.
- Invoke specialized agents (Bug Repair, Feature Planning, Cross-Agent Routing) on demand.
- Full audit trail from funding transaction to task completion.

### For the Frontier OS Ecosystem
- NANDA interoperability allows agent.bay pipelines to delegate to external networks.
- Shared evolution metadata creates a community knowledge graph across pipelines.
- Governance hooks allow DAOs and orgs to manage pipeline upgrades collectively.

---

## Built-In Pipelines (Launch Catalog)

| Pipeline | Roles | Description |
|----------|-------|-------------|
| Ralph Hive — Bug Repair Loop | Observer, Architect, Auditor | Log monitoring, patching, and self-improving repair cycles |
| Ralph Hive — Feature Planner | Planner | GitManager-integrated feature planning with safe branching |
| NANDA Cross-Agent Bridge | All | Cross-network task routing to external specialists via NANDA |

---

## Related Pages

- [[Core Concepts]] — Data types, roles, tasks, and routing logs
- [[Self-Evolving Agent Structures]] — How pipelines learn and adapt
- [[Bitrefill Funding and x402 Payments]] — How payments and balances work
- [[Architecture]] — System design and layers
- [[Roadmap]] — What’s coming next