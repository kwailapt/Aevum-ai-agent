# Aevum AI Agent

> **GitHub-native AI Agent workspace — powered by AgentCard & PACR protocol.**

Aevum AI Agent transforms a GitHub repository into a persistent AI agent operating system. It implements the **AgentCard** (structured identity) and **PACR 6-tuple** (physics-grounded causal audit) protocols natively — the same protocols used by EON OS.

## Core Idea

```
GitHub Repo = Workspace + Role + Memory + Skills + Audit Trail
                │         │        │         │           │
                ▼         ▼        ▼         ▼           ▼
             src/    .agentcard/  .eon/    SKILLS/    .eon/evidence-ledger.jsonl
```

Every task the agent performs leaves a **PACR record** — a physically annotated causal trace that records _who_ did _what_, _why_, and _how much energy it cost_.

## Architecture

| Layer | Directory | Format | Purpose |
|-------|-----------|--------|---------|
| **Role** | `.agentcard/builder.json` | AgentCard JSON | Structured agent identity (capabilities, pricing, trust tier) |
| **Memory (+)** | `.eon/capital-cache.json` | Capital Cache JSON | Successful patterns — auto-upgrading Trust Tiers |
| **Memory (−)** | `.eon/rule-ir-cache.json` | Rule-IR JSON | Failure signatures — append-only immunity |
| **Audit** | `.eon/evidence-ledger.jsonl` | PACR JSONL | Every task completion → one PACR 6-tuple |
| **Tasks** | `TASKS/` | Markdown | Backlog → In-Progress → Done lifecycle |
| **Skills** | `SKILLS/registry.json` | JSON registry | Reusable skill templates (generated from Capital Cache) |

## PACR 6-Tuple

Each task completion generates a PACR record:

| Symbol | Name | Meaning |
|--------|------|---------|
| ι | Causal Identity | Unique task identifier (ULID) |
| Π | Predecessor Set | Causal chain — which tasks preceded this one |
| Λ | Landauer Cost | Energy cost in joules (Landauer bound) |
| Ω | Resource Triple | (Energy, Time, Space) constraint surface |
| Γ | Cognitive Split | (S_T, H_T) — statistical complexity + entropy rate |
| P | Payload | Task-specific data (files changed, tests passed, outcome) |

## Dual Memory System

### Positive Assets — Capital Cache
```
1st success  → candidate
3 successes + 70% rate → verified
10 successes + 85% rate → default (auto-template for new tasks)
```

### Negative Assets — Rule-IR
```
Task failure → classify (FloodAttack / FutileDrift / RewardHacking)
             → SHA-256 signature
             → write to rule-ir-cache.json
             → auto-block similar future tasks
```

## Relationship with OpenClaw & EON OS

**AgentCard & PACR is the common language.** GitHub Claw, OpenClaw, and EON OS are three runtimes of the same protocol:

```
AgentCard & PACR (IETF standard)
    │
    ├── GitHub Claw (this repo)     ← lightweight, GitHub-native, zero install
    ├── OpenClaw                     ← general purpose, 24/7 autonomous
    └── EON OS                       ← enterprise, physical audit, multi-agent
```

**Zero-migration upgrade path**: Start with GitHub Claw. When you need 24/7 autonomy, install OpenClaw. When you need physical audit + cross-repo immunity, upgrade to EON OS. The `.eon/` data never needs conversion.

## Quick Start

### 1. Clone this repo
```bash
git clone https://github.com/kwailapt/Aevum-ai-agent.git
cd Aevum-ai-agent
```

### 2. Start Claude Code
```bash
claude
```

### 3. Initialize the agent session
Paste this prompt into Claude Code:

```
Read .agentcard/builder.json to confirm your identity.
Read .eon/session-init.json for current memory state.
Read .eon/rule-ir-cache.json to load known failure patterns.
Read .eon/capital-cache.json to check available skill templates.
Read TASKS/backlog.md for pending tasks.

Select the highest priority task and begin execution.
```

### 4. Task Lifecycle
```
Backlog → Session Init → Execute (code → lint → test → PR)
       → GitHub Actions verify → Merge
       → Write PACR → .eon/evidence-ledger.jsonl
       → Success → update Capital Cache Trust Tier
       → Failure → write Rule-IR signature
       → Done → archive to TASKS/done.md
```

## License

Apache-2.0 — same as the AgentCard protocol specification.

---

**Built on the principle that every computation has an irreducible energy cost, and every agent action must leave a verifiable causal trace.**
