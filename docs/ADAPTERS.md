# Runtime Adapters

## Overview

The same Superpowers workflow should be usable across different execution environments. This document keeps the runtime split explicit.

## Adapter matrix

| Runtime | Install / Entry | Native strengths | Main fallback |
|---|---|---|---|
| Claude Code | `CLAUDE.md`, plugin assets | native task objects, strong subagent flow | still write plans and verify manually when needed |
| Codex | `.codex/INSTALL.md`, `docs/README.codex.md` | native skill discovery, multi-agent when enabled | use written prompts when named agents are unavailable |
| Local models | `docs/README.local-models.md` | local/private/cheap execution | use `executing-plans` when no subagent/task primitives exist |
| Marcus/OpenClaw | `docs/README.openclaw.md` + `docs/OBSIDIAN.md` | shared workspace and local orchestration | rely on Obsidian for durable handoff and explicit next actions |

## Core-to-adapter mapping

| Core workflow step | Claude | Codex | Local / OpenClaw |
|---|---|---|---|
| Brainstorm | native skill flow | native skill flow | same prompts, often more explicitly written down |
| Plan | native tasks plus plan doc | plan doc plus Codex-native equivalents | plan doc first |
| Execute | subagents or task-native execution | subagents when enabled | single-session or external orchestration |
| Review | structured reviewer agents | worker-agent adaptation | manual review checklist if subagents unavailable |
| Finish | branch cleanup and verification | same, with Codex constraints noted | same, but keep handoff notes in Obsidian |

## Why Obsidian matters more in the local lane

Cloud runtimes often keep enough context in-session to survive a focused build.

Local and OpenClaw-style workflows benefit from explicit durable notes because:
- model context is more variable
- agents may be swapped more frequently
- cheaper lanes are more likely to require handoffs
- local infrastructure work often spans multiple sessions

That is why the local adapter includes a required Obsidian path.
