# Superpowers for MarcusRawlins

A working fork of Superpowers organized around a cross-agent core instead of a Claude-only worldview.

This fork is for real build execution across:
- Claude Code
- Codex
- local runtimes and local models
- Marcus/OpenClaw workflows that need a clear Obsidian handoff path

The goal is simple: anytime we build something, we should be using Superpowers.

## What this fork is optimizing for

Superpowers already has strong process discipline. The gap was packaging and discoverability for teams that switch between cloud agents, Codex, and local lanes.

This fork keeps the core skills, but makes the operating model explicit:
- core workflow first
- adapter-specific runtime guidance second
- Obsidian as the durable planning and decision layer

## Cross-agent architecture

Read these in order:

1. `docs/ARCHITECTURE.md`
2. `docs/ADAPTERS.md`
3. Runtime-specific quickstarts:
   - `docs/README.claude.md`
   - `docs/README.codex.md`
   - `docs/README.local-models.md`
   - `docs/README.openclaw.md`
4. `docs/OBSIDIAN.md`

## Core workflow

This fork treats the following as the default build workflow regardless of runtime:

1. `brainstorming`
2. `writing-plans`
3. `subagent-driven-development` when the runtime supports subagents
4. `executing-plans` when the runtime does not
5. `test-driven-development`
6. `requesting-code-review`
7. `finishing-a-development-branch`

If you are building something new and you are not using this workflow, you are leaving quality on the table.

## Compatibility summary

| Layer | Status | Notes |
|---|---|---|
| Core Superpowers skills | First-class | Shared methodology across all runtimes |
| Claude Code | First-class | Best native tasking experience |
| Codex | First-class | Native skill discovery plus tool mapping |
| Local models | Supported | Use the same process, with runtime-specific fallbacks |
| Marcus/OpenClaw lane | Supported | Uses local/runtime docs plus explicit Obsidian path |

## Runtime quickstarts

### Claude Code

Start with the existing Claude-oriented setup, then follow:
- `CLAUDE.md`
- `docs/README.claude.md`

### Codex

Start with:
- `.codex/INSTALL.md`
- `docs/README.codex.md`

### Local models and OpenClaw-adjacent workflows

Start with:
- `docs/README.local-models.md`
- `docs/README.openclaw.md`
- `docs/OBSIDIAN.md`

This is the right lane when you want Marcus/OpenClaw to work from the same planning system and preserve decisions in Obsidian.

## Obsidian is part of the system

This fork now treats Obsidian as part of the operating model, not an optional afterthought.

Use Obsidian for:
- approved designs
- implementation plans
- deployment decisions
- operating notes
- handoff context across agents

See `docs/OBSIDIAN.md` for the exact pathing model.

## Important boundary

This repository is a working fork for MarcusRawlins operations. It is not a claim that these fork-specific docs belong upstream. If we ever propose upstream changes, we should keep them narrow, evidence-based, and approved by a human first.

## Existing docs retained

The repo still includes the original runtime-specific assets already present:
- `docs/README.codex.md`
- `docs/README.opencode.md`
- `CLAUDE.md`
- `GEMINI.md`

This README changes the entry point: start from the shared core, then drop into the adapter that matches the runtime you are actually using.
