# Superpowers for Local Models and OpenClaw-Adjacent Workflows

This is the adapter for local-first execution.

It is the right default when Marcus, OpenClaw, LM Studio, or another local runtime is part of the loop.

## What this adapter is for

Use this lane when you want:
- local/private execution
- lower-cost iteration
- shared filesystem access across tools
- durable project continuity through Obsidian

## Required operating pattern

### 1. Start with Superpowers

Do not begin with ad hoc prompts.

Start with one of:
- `brainstorming`
- `writing-plans`
- `executing-plans`
- `subagent-driven-development` if your local runtime actually supports multi-agent execution

### 2. Keep the plan durable

Before or during execution, save the durable project artifact in Obsidian.

At minimum, store:
- problem statement
- chosen approach
- plan or next actions
- verification notes
- links to the working repo or workspace

### 3. Use explicit handoffs

When the runtime is weaker than Claude or Codex, compensate with better written context.

That means every handoff should state:
- current objective
- exact files or repo path
- current branch if applicable
- next action
- verification command

## Recommended workspace pattern

For Marcus/OpenClaw workflows, prefer a shared local workspace outside tool-specific home directories, plus an Obsidian note that points back to it.

## When to use `executing-plans`

Use `executing-plans` instead of `subagent-driven-development` when:
- the runtime has no real subagent support
- local models are too small for reliable delegation
- you need tighter human checkpoints

## Required companion doc

Use this adapter together with:
- `docs/OBSIDIAN.md`

Without the Obsidian layer, local execution becomes harder to resume cleanly.
