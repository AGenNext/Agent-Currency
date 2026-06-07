# Agent Currency

**Agent Currency** defines the value, pricing, metering, settlement, and audit primitives for agentic systems.

It is not a coin, token, or speculative asset. It is a governed accounting layer for measuring work performed by agents, tools, models, humans, and services.

## Purpose

Agent Currency provides a canonical contract for:

- pricing agent work
- metering usage
- recording value events
- representing settlement obligations
- auditing cost, reward, and compensation
- supporting multi-currency and non-monetary value units
- preventing untraceable autonomous spending

## Core Principle

Every value movement must be:

- attributable
- authorized
- metered
- priced
- auditable
- reversible or dispute-aware
- tenant-scoped
- policy-bound
- trace-linked

## What This Is Not

Agent Currency is not:

- a cryptocurrency
- a blockchain requirement
- a payment processor
- a wallet
- a bank ledger
- a replacement for legal contracts

It is the canonical value contract used by the Agent Fabric.

## Canonical Entities

| Entity | Purpose |
| --- | --- |
| `CurrencyUnit` | ISO currency, credit, tokenized internal unit, time unit, or value unit |
| `ValueEvent` | Immutable record of measured value movement |
| `MeterReading` | Usage measurement from an agent, model, tool, or service |
| `PriceSchedule` | Pricing policy for a capability, tool, model, tenant, or contract |
| `SettlementIntent` | Intent to settle a value obligation |
| `SettlementRecord` | Finalized settlement result from a payment or accounting system |
| `DisputeRecord` | Dispute, reversal, correction, or reconciliation event |
| `BudgetPolicy` | Guardrail for spend, reward, rate, or quota |

## Repository Status

This repository contains the initial conformance scaffold for Agent Currency:

- TypeScript package
- JSON Schema contracts
- validation helpers
- conformance policy
- CI workflow

## Commands

```bash
pnpm install
pnpm typecheck
pnpm test
pnpm build
```

## License

Copyright AGenNext. License pending.
