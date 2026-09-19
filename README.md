# Enterprise Git History Rewriting & Commit Telemetry Platform

<div align="center">

[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/MishraShardendu22/git-metadata-rewriter)
[![CI Status](https://github.com/MishraShardendu22/git-metadata-rewriter/actions/workflows/ci.yml/badge.svg)](https://github.com/MishraShardendu22/git-metadata-rewriter/actions/workflows/ci.yml)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-red.svg)](LICENSE)
[![Architecture: Microservices](https://img.shields.io/badge/Architecture-Microservices-blue.svg)](#conceptual-architecture)
[![Frontend: Go Templ](https://img.shields.io/badge/Frontend-Go%20Templ-orange.svg)](https://templ.guide)
[![Runtime: Go 1.25](https://img.shields.io/badge/Runtime-Go%201.25%2B-00ADD8?logo=go)](https://go.dev)

<p align="center">
  <b>High-performance Go microservice engine and compiled Go + Templ web console engineered to safely re-anchor Git commit graphs, simulate realistic diurnal timestamp distributions, and execute sandboxed history filter pipelines.</b>
</p>

</div>

---

> [!IMPORTANT]
> **PROPRIETARY & CLOSED-SOURCE SPECIFICATION**
> This repository serves as the official public product showcase, architectural specification, and capability documentation. The underlying source code, sandboxing engines, AI distribution algorithms, and commit graph manipulators are strictly **closed source and proprietary**, owned by **Shardendu Mishra**.
> Unauthorized duplication, reproduction, reverse engineering, or commercial imitation is prohibited under international intellectual property law.

---

## Live Resources

- **Video Demonstration**: [YouTube Walkthrough](https://www.youtube.com/watch?v=jHUGKcj5OwE)
- **Developer Portfolio**: [mishrashardendu22.is-a.dev](https://mishrashardendu22.is-a.dev)
- **Security Policy**: [SECURITY.md](SECURITY.md)
- **Commercial Licensing Guide**: [CONTRIBUTING.md](CONTRIBUTING.md)

---

## Executive Overview

Programmatically manipulating Git commit histories (timestamps, author identities, commit signatures) has historically been an error-prone, destructive task prone to dangling trees, corrupt object databases, and unnatural linear time-clustering that breaks audit verification.

The **Enterprise Git History Rewriting & Commit Telemetry Platform** delivers a resilient, microservice-based architecture that guarantees host isolation and object verification:
1. **Interactive History Telemetry Dashboard**: Type-safe, server-rendered interface built with Go and `templ` (sub-millisecond latency, zero Node.js footprint).
2. **Rewriter REST API Microservice**: Dispatches history modification jobs, previews commit diffs, and manages stage telemetry.
3. **Sandboxed Rewriter Worker**: Runs within ephemeral `/tmp/rewriter-workspaces/<job-id>` sandboxes, completely isolating host repositories.

---

## Core Capabilities

| Capability | Specification | Enterprise Benefit |
| :--- | :--- | :--- |
| **Sandboxed Workspace Isolation** | Ephemeral `/tmp/rewriter-workspaces/<job-id>` sandboxes with reflog backup | Zero risk of corrupting developer or production host repositories |
| **AI Diurnal Timestamp Modeling** | Interfaces with LLM reasoning models to generate human developer activity patterns | Avoids unnatural burst signatures, creating realistic historical activity curves |
| **Deterministic Time Interpolation** | Linear distribution algorithm with realistic working-hours offset | Predictable, audit-compliant commit spacing across defined temporal windows |
| **Cryptographic Integrity Verification** | Mandatory `git fsck --full` verification across all rewritten trees | Guarantees zero corrupted tree objects or missing blob hashes |
| **Dry-Run Non-Destructive Preview** | Interactive visual diff of original vs rewritten commit hashes and dates | Eliminates accidental overwrites; requires explicit verification before remote push |
| **Microservice Architecture** | Decoupled REST server (`backend/`) and background worker (`worker/`) | Scales independently and handles multi-repository batch jobs asynchronously |

---

## Conceptual Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                 Go + Templ Web Dashboard                   │
│         (Compiled Type-Safe SSR Frontend /web)              │
└───────────────┬─────────────────────────────┬───────────────┘
                │ Form Submission / Trigger   │ Live Telemetry Polling
                ▼                             ▼
┌─────────────────────────────────────────────────────────────┐
│                  Go Backend REST Server                     │
│        (HTTP API · Job Store · Preview Diff Service)        │
└───────────────┬─────────────────────────────────────────────┘
                │ Work Queue / Context Dispatch
                ▼
┌─────────────────────────────────────────────────────────────┐
│                 Rewriter Worker Engine                      │
│   (Sandboxed Git Executor · Graph Parser · LLM Client)      │
└───────┬──────────────────────┬──────────────────────┬───────┘
        │ Bare Clone / Fetch   │ AI Distribution API  │ Filter-Branch
        ▼                      ▼                      ▼
┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐
│ Sandboxed /tmp   │   │ OpenRouter /     │   │ Target Git       │
│ Workspace        │   │ Gemini APIs      │   │ Remote (SSH)     │
└──────────────────┘   └──────────────────┘   └──────────────────┘
```

---

## Pipeline Execution Stages

```text
[Stage 1: Sandboxed Clone]
    │ Clones bare repository into ephemeral /tmp workspace
    ▼
[Stage 2: Commit Graph Traversal]
    │ Parses DAG: git log --reverse --format="%H|%an|%ae|%ad|%s"
    ▼
[Stage 3: Temporal Simulation]
    │ Generates realistic timestamps (AI model or linear spacing)
    ▼
[Stage 4: History Rewrite Pipeline]
    │ Executes git filter-branch / git-filter-repo with environment hooks
    ▼
[Stage 5: Object Verification]
    │ Full verification: git fsck --full guarantees 100% object integrity
    ▼
[Stage 6: Preview / Remote Sync]
    │ Visual diff preview in Templ UI; optional force-with-lease push
```

---

## Commercial Licensing & Enterprise Inquiries

Access to the proprietary implementation codebase, pre-built Docker containers, and enterprise migration tooling is provided exclusively under commercial agreement.

- **Author & Copyright Holder**: Shardendu Mishra
- **Direct Email**: mishrashardendu22@gmail.com
- **Website**: [mishrashardendu22.is-a.dev](https://mishrashardendu22.is-a.dev)
- **GitHub Profile**: [@MishraShardendu22](https://github.com/MishraShardendu22)

---

## License

Copyright &copy; 2026 Shardendu Mishra. All Rights Reserved.
This project is proprietary and closed-source software. See [LICENSE](LICENSE) for full terms.
