# Cross-Agent Architecture

## Purpose

This fork organizes Superpowers into two layers:

1. Core process that should travel across runtimes
2. Adapter guidance for each runtime's actual tool model

That keeps the workflow stable even when the execution lane changes.

## Layer 1: Core

The core is the part that should remain constant:
- skill-first operation
- structured brainstorming before implementation
- written plans with explicit files and verification
- TDD when writing code
- deliberate review before completion
- branch hygiene and verification

In practice, the core lives in the shared skills already in this repo.

## Layer 2: Adapters

Adapters explain how the same workflow lands in each runtime.

### Claude adapter

Strengths:
- native task management
- mature skill ergonomics
- strongest visibility for task status

Primary docs:
- `CLAUDE.md`
- `docs/README.claude.md`

### Codex adapter

Strengths:
- native skill discovery
- strong code execution loop
- subagent support when multi-agent is enabled

Primary docs:
- `.codex/INSTALL.md`
- `docs/README.codex.md`
- `skills/using-superpowers/references/codex-tools.md`

### Local-model adapter

Strengths:
- low-cost execution
- private/local-first workflows
- useful for Marcus/OpenClaw and LM Studio lanes

Tradeoffs:
- may lack native task primitives
- may require more explicit handoff structure
- benefits from stronger written context in Obsidian

Primary docs:
- `docs/README.local-models.md`
- `docs/OBSIDIAN.md`

## Decision rule

Choose runtime by execution context, not by process.

- If you need the best native tasking: use Claude
- If you want Codex-native flow: use Codex
- If you want local/private/cheap execution: use local models or OpenClaw-adjacent lanes

But in all three cases, keep the same Superpowers workflow.

## Durable memory rule

Chat context is temporary.

The durable operating layer is Obsidian.

That means major outputs should be saved or linked there:
- design notes
- plans
- active operating docs
- deployment notes
- project decisions

## Default build stance

For MarcusRawlins work, the default assumption is:
- building starts in Superpowers
- plans become durable in Obsidian
- runtime choice is a delivery detail, not the workflow definition
