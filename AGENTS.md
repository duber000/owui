---
type: Agent Instructions
title: AGENTS.md — owui repository guide
description: Guidelines, verification commands, and architecture notes for agents working in owui.
tags: [agents, conventions, kukicha, owui, cli, llm, mcp]
generated: { by: mistral/vibe, at: 2026-12-01T04:00:00Z }
verified:
stale_after: 2026-12-26T00:00:00Z
status: stable
sources:
  - id: repo-tree
    resource: /
    title: Repository source tree
---

# AGENTS.md — owui repository guide

Guidelines, verification commands, and architecture notes for agents working in `owui`.

## Overview

`owui` is a terminal coding-agent CLI written in Kukicha. It streams chat completions from any OpenAI-compatible endpoint (`stdlib/llm/chat`), discovers and dispatches tools over MCP (`stdlib/mcp`), and exposes built-in sandboxed file/shell tools (`stdlib/sandbox`, `stdlib/shell` + `stdlib/shellguard`, `stdlib/netguard`). The CLI is built on `stdlib/cli` with real subcommands; one-shot and chat agent modes live behind the root command's default action.

| File | Responsibility |
|------|----------------|
| `main.kuki` | App definition (flags, subcommands, default action) + chat/tools/models/health/config/configure |
| `commands.kuki` | sessions/resources/prompts/prompt/completion/version subcommands |
| `run.kuki` | Agent mode: one-shot + chat loop, approval gate, system prompt, `@file`, error mapping |
| `agent.kuki` | LLM ↔ tool loop: streaming, retries, parallel calls, clipping, compaction, usage |
| `bridge.kuki` | Multi-server MCP client: tools/resources/prompts, routing, timeouts |
| `config.kuki` | Layered config (env > `owui.json` > global file > preset > defaults), approval policy |
| `local_tools.kuki` | Built-in tools and their safety policy |
| `session.kuki`, `events.kuki` | JSONL session persistence; `--json` event emitter |

## Commands

```bash
kukicha check ./...        # type check — expect zero errors AND zero warnings
kukicha fmt --check .      # formatting (kukicha fmt -w . to fix)
kukicha test ./...         # unit tests (*_test.kuki, stdlib/test assertions)
kukicha build .            # produces ./owui and a generated ./main.go
```

`kukicha test` / `build` leave generated `*_test.go` and `main.go` next to the sources (gitignored). If a `.kuki` test file is deleted, delete its generated `.go` too or `go test` keeps running the stale version. Delete `./owui`, `main.go`, and `*_test.go` after builds before staging.

## Critical Rules & Invariants

### 1. CLI dispatch
- The root command's `DefaultActionE` is agent mode. `stdlib/cli` dispatches on the **first bare token**, so an unquoted prompt that starts with a subcommand word (`owui tools are great`) runs the subcommand — that is expected; quote such prompts.
- Bare `owui` prints help (exit 0). Usage errors exit 2 via `cli`; runtime failures exit 1 via `ActionE`. `health` must return an error when any check fails, and its `--json` form must still `cli.ExitCode(1)` after printing.
- New flags go on `buildApp()`; flags that subcommands also need are `GlobalFlag`s (`--json`, `--quiet`). Keep `--tools` working — foamy parses its stderr indicators.

### 2. Message history hygiene
- Every assistant message carrying `tool_calls` **must** be followed by one `tool` message per call (matching ids) or the next request is rejected. On `max_rounds` the pending calls are dropped and only the text is appended.
- The final assistant reply **is appended** to `RunResult.Messages` — chat memory and session files depend on it.
- All tool results reach the model through `clipResult`; built-in tools must additionally cap their own output (read_file lines, search matches, command bytes). Never bypass this.

### 3. Approvals and parallelism
- `dispatchLocalTool` calls `requestApproval` before any state change; `readOnlyCommand` decides which commands skip it. `Agent.ParallelTools` must be false whenever a prompt may appear (concurrent prompts collide).

### 4. stdout discipline
- In `--json` mode **only** `events.kuki` output goes to stdout. Tool indicators, thinking, banners, and warnings go to stderr in every mode.

### 5. Kukicha gotchas hit in this repo
- Import `stdlib/ctx` as `ctxpkg` and never name a parameter `ctx` — the transpiler rewrites any `ctx.` to the package alias (still broken in kukicha v0.86.12 and main; upstream bd-aa6c9afda984).
- Compare variant enums with `is`, never `equals` — it lowers to a plain Go interface comparison that checks green even with non-comparable payloads and panics at runtime (upstream lint ask bd-0a110573ac51).
- `defer f() onerr …` is invalid; in error-returning functions plain `defer f()` propagates. Use `defer onerr` for error-only cleanup.
- `make(channel of T)` (the bare paren-less spelling does not parse — upstream bd-9f6ba28f90f3), `for i from a through b` for inclusive bounds, `strpkg.Lines` is a plain split (keeps `\r` from CRLF and the trailing empty line).

<!-- kukicha:start -->
# Kukicha

Kukicha is a readable, statically typed language that transpiles to Go — same toolchain, modules, and semantics — with pipes, `onerr`, enums, if-expressions, and English operators instead of Go's C-style symbol load. This project is a Kukicha project — compile and run `.kuki` files with the `kukicha` compiler (v0.86.14).

The full language + stdlib reference is installed as the `kukicha` skill at [.agents/skills/kukicha/SKILL.md](.agents/skills/kukicha/SKILL.md) — read it before writing or reviewing `.kuki` code. It is compiler-owned and regenerated by `kukicha init` (or the first build after a compiler upgrade); don't hand-edit it.

<!-- kukicha:end -->

<!-- foamy:start -->
# Foamy

Foamy is a local web app and multi-agent coordination system for AI coding agents. It provides session kanban, diff approvals (Tasting Room), visual editors, and the 2D Kukicha Valley / Household spatial coordination protocol backed by SQLite, talking to vibe or goose ACP agents.

The multi-agent coordination and village protocol guide is installed as the `foamy` skill at [.agents/skills/foamy/SKILL.md](.agents/skills/foamy/SKILL.md) — read it before delegating tasks, handling couriers, or interacting with the Town Ledger. It is regenerated by `foamy init`; don't hand-edit it.

<!-- foamy:end -->
