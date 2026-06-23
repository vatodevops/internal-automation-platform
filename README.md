# Internal Automation Platform

> Sanitized Platform Engineering / SRE case study for a personal operations platform: messaging gateway, scheduled jobs, runbooks, knowledge management, memory/context layers and human-in-the-loop automation.

## Summary

This repository documents a real internal automation platform operated as a production-like system, but published with strict privacy boundaries. The system is centered on a personal operations agent that coordinates scheduled jobs, event-driven workflows, runbooks, source ingestion, memory/search layers and external specialist workers.

The goal is not to present “AI chat” as magic. The goal is to show platform thinking:

- repeatable operational loops instead of ad-hoc manual work;
- clear boundaries between chat, memory, runbooks, knowledge and raw artifacts;
- scheduled health/update/backup workflows;
- event-driven hooks for engineering workflows;
- privacy controls around personal data, credentials and logs;
- lightweight observability through dashboards, reports and runbook outcomes.

All details are sanitized. No secrets, tokens, OAuth stores, chat transcripts, personal memory dumps, private paths, internal hostnames, IP maps or sensitive logs are included.

## Why this matters for Platform / SRE / DevOps roles

This case study demonstrates the same skills needed in internal platform work:

- turning recurring operations into reliable automation;
- choosing the right persistence layer for the right kind of knowledge;
- defining safe publication and secret-handling boundaries;
- maintaining scheduled jobs and event-driven integrations;
- documenting workflows so the system can be operated and improved over time;
- using automation to reduce toil without removing human review where risk is high.

## Architecture

![Sanitized architecture](diagrams/architecture-sanitized.svg)

| Layer | Public-safe description | Role |
|---|---|---|
| Messaging gateway | Telegram-style operator interface with topic separation | Human control plane and delivery channel |
| Orchestrator agent | Personal operations assistant | Routes tasks, applies runbooks, verifies outcomes |
| Skills / runbooks | Reusable procedural memory | Keeps known-good workflows out of fragile chat history |
| Scheduler | Cron-style scheduled jobs | Update checks, health reports, backups, career/task nudges |
| Event hooks | Webhook-driven workflows | Reacts to external engineering events such as repository activity |
| Knowledge base | Obsidian-style Markdown vault | Human-readable notes, decisions, source analysis and plans |
| Artifact store | NAS/object-store style storage | Media, transcripts, backups, raw exports and heavy reports |
| Context / memory | Hybrid search and memory layers | Retrieval over past sessions, durable facts and broader context |
| Specialist workers | External coding/research agents | Bounded execution for coding, review, research and summarization |

## Design principles

### 1. Separate durable knowledge from transient chat

Chat is useful for interaction, but it is not the long-term system of record. The platform separates:

- **runbooks** for reusable procedures;
- **knowledge base notes** for human-readable decisions and project context;
- **artifact storage** for heavy raw data;
- **memory/context layers** for compact facts and searchable history;
- **scheduled outputs** for recurring operational reports.

### 2. Automate recurring checks, not risky decisions

The platform runs recurring health, update, backup and review checks. It can summarize state and propose actions, but risky changes still require scoped review, verification and rollback planning.

### 3. Treat privacy as an architecture boundary

The public version intentionally excludes raw chat, personal memory, exact file paths, tokens, OAuth stores, API keys, private service URLs, provider account data and sensitive logs.

### 4. Use small composable loops

Each automation loop has a trigger, output, risk and next improvement. This prevents the platform from becoming a pile of disconnected scripts.

## Case study 1 — Scheduled operations and health checks

### Problem

Personal infrastructure and automation systems degrade silently if update checks, backups, memory cleanup and health checks depend on manual attention.

### Approach

The platform uses scheduled jobs for recurring operational loops:

- update watchdogs;
- plugin/update checks;
- weekly health/security reporting;
- safe backup verification;
- memory/context review;
- retrieval index refresh;
- career-transition nudges based on a live plan.

Each job is designed to either deliver a short actionable report or stay quiet when there is nothing useful to say.

### Evidence

- Runbook: [`runbooks/scheduled-operations.md`](runbooks/scheduled-operations.md)
- Sanitized job manifest: [`snippets/scheduled-jobs-sanitized.yaml`](snippets/scheduled-jobs-sanitized.yaml)

### Platform value

- Converts recurring operational hygiene into scheduled loops.
- Reduces notification noise by using script-only silent success where appropriate.
- Keeps outputs actionable instead of dumping raw logs.
- Makes recurring workflows visible and reviewable.

## Case study 2 — Source ingestion to decision/action loop

### Problem

Research, GitHub repositories, technical videos and social posts can easily become “saved summaries” with no operational effect.

### Approach

The platform uses a source-to-decision workflow:

1. Capture the source.
2. Extract or transcribe content when needed.
3. Store heavy/raw artifacts outside the note vault.
4. Create a lightweight source note.
5. Decide whether the source changes a workflow, runbook, architecture decision or no action.
6. Implement cheap safe improvements when appropriate.
7. Link the outcome back into the knowledge base.

### Evidence

- Workflow: [`workflows/source-to-decision-loop.md`](workflows/source-to-decision-loop.md)

### Platform value

- Prevents research from becoming passive bookmarking.
- Creates an audit trail from source → judgement → action.
- Separates raw artifacts from curated knowledge.
- Encourages implementation only when there is a clear operational fit.

## Privacy and publication boundary

Safe to publish:

- high-level architecture;
- sanitized loop registry;
- sanitized job categories;
- runbooks and workflow patterns;
- architecture decisions without personal content;
- fake or redacted snippets.

Do **not** publish:

- API keys, tokens, OAuth stores, `.env` files or private keys;
- raw chat transcripts or personal memory dumps;
- exact internal paths, hostnames, IP maps or service URLs;
- provider billing/account details;
- health, finance, work-confidential or family/personal data;
- raw logs containing private identifiers.

## Repository structure

```text
internal-automation-platform/
├── README.md
├── diagrams/
│   └── architecture-sanitized.svg
├── runbooks/
│   ├── scheduled-operations.md
│   └── privacy-boundary.md
├── workflows/
│   └── source-to-decision-loop.md
└── snippets/
    └── scheduled-jobs-sanitized.yaml
```

## Interview talking points

- How to design a personal/internal platform as a set of observable automation loops.
- How to decide what belongs in memory, runbooks, a knowledge base or artifact storage.
- How to automate recurring work while preserving human review for risky actions.
- How to design safe boundaries around secrets, personal data and logs.
- How event-driven workflows and scheduled jobs complement each other.
- How AI-assisted operations can be framed as platform engineering, not hype.

## Current publication status

Draft public-safe case study. Recommended next step: review the privacy boundary and decide whether to publish as a GitHub repository after final sanitization.
