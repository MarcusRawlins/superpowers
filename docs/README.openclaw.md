# Superpowers for Marcus with OpenClaw

This guide is the explicit OpenClaw path.

Use it when Marcus is driving work through OpenClaw or another local orchestration layer and needs the same Superpowers discipline used in Claude or Codex.

## Required stack

1. Superpowers workflow
2. local shared repo/workspace
3. Obsidian operating note

## Start sequence

1. Open the project repo in the shared local workspace
2. Open the matching Obsidian project note
3. Start with `brainstorming` or `writing-plans`
4. Use `executing-plans` unless OpenClaw has reliable subagent behavior for the task
5. Record verification and next actions back in Obsidian

## Why this path exists

OpenClaw may not mirror Claude's task primitives or Codex's multi-agent behavior exactly.

So the portable contract becomes:
- Superpowers defines the workflow
- OpenClaw runs the work in the chosen local lane
- Obsidian preserves the durable state between sessions and agents

## Minimum handoff bundle

Every OpenClaw handoff should include:
- repo path
- active branch
- objective
- exact files in scope
- verification command
- link or path to the Obsidian note

## Companion docs

Read together with:
- `docs/README.local-models.md`
- `docs/OBSIDIAN.md`
- `docs/ARCHITECTURE.md`
