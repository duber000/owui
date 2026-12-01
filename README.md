# owui — CLI agent powered by any OpenAI-compatible LLM + MCP

A terminal-native coding agent that talks to any OpenAI-compatible LLM endpoint ([Open WebUI](https://github.com/open-webui/open-webui), [Hetzner Inference](https://docs.hetzner.com/general/company-and-policy/experiments/inference/), OpenAI, Ollama, …) and connects to any [MCP](https://modelcontextprotocol.io) servers for tools, resources, and prompts.

```
┌─────────┐     chat/completions        ┌────────────────┐
│         │ ────────────────────────→    │  LLM endpoint   │
│  owui   │ ←── stream + tool_calls ──  │  (Open WebUI /  │
│  (CLI)  │                             │   Hetzner /     │
│         │                             │   OpenAI / …)   │
│         │     MCP (streamable-http)   └────────────────┘
│         │ ──── CallTool ────────────→ ┌────────────────┐
│         │ ←─── results ────────────── │  MCP Server(s)  │
└─────────┘                             └────────────────┘
          └── built-in sandboxed tools ─────────────────┘
               read_file / write_file / edit_file / list_dir
               search_files / grep_files / run_command
```

**Tools are discovered dynamically.** At startup, owui connects to each configured MCP server and calls `ListTools` — whatever endpoints your instance exposes become available to the model automatically. Tool names are prefixed with the server name (e.g. `terminal_execute_command`) so there are no collisions across servers. Servers that expose **resources** get a synthetic `read_resource` tool; **prompts** can be listed and run with `owui prompts` / `owui prompt <name>`.

**Built-in tools run without any MCP server.** Even with no MCP configured, owui exposes a sandboxed set of file and shell tools using kernel-level path confinement (`os.Root`), a command allowlist, a subcommand policy (`stdlib/shellguard`), per-call timeouts, and output caps.

**Context hygiene is enforced, not trusted.** Reads are line-limited, searches are match-limited, binaries are refused, every tool result is clipped before it reaches the model, and long conversations have old tool results elided — one huge `grep` cannot end a session.

Built with [Kukicha](https://kukicha.org) and its stdlib (`stdlib/llm/chat`, `stdlib/mcp`, `stdlib/sandbox`, `stdlib/netguard`, `stdlib/shell`, `stdlib/shellguard`, `stdlib/cli`).

## Install

```bash
git clone https://github.com/you/owui.git && cd owui
kukicha build .
# binary at ./owui  (optional: stamp a version)
go build -ldflags "-X main.version=1.2.0" -o owui .
```

## Configure

owui targets any OpenAI-compatible endpoint via a **provider preset** that fills in the base URL, chat-completions path, models-list path, and the conventional API-key env var. Any of those can be overridden individually.

| Provider | Base URL | Chat path | Models path | API key env var |
|----------|----------|-----------|-------------|-----------------|
| `openwebui` *(default)* | `http://localhost:3000` | `/api/chat/completions` | `/api/models` | — |
| `hetzner` | `https://inference.hetzner.com/api/v1` | `/chat/completions` | `/models` | `HETZNER_VLLM_API_KEY` |
| `openai` | `https://api.openai.com/v1` | `/chat/completions` | `/models` | `OPENAI_API_KEY` |
| `ollama` | `http://localhost:11434/v1` | `/chat/completions` | `/models` | — |
| `custom` | *(you set it)* | *(you set it)* | *(you set it)* | — |

```bash
# Hetzner — provider preset handles everything, just set the key
export OWUI_PROVIDER=hetzner
export HETZNER_VLLM_API_KEY="..."
export OWUI_MODEL="Qwen/Qwen3.6-35B-A3B-FP8"

# Open WebUI — legacy fields still work (provider defaults to openwebui)
export OWUI_WEBUI_URL="http://localhost:3000"
export OWUI_WEBUI_API_KEY="sk-..."
export OWUI_MODEL="llama3.1"

# Or interactive wizard (saves to ~/.config/owui/config.json)
owui configure

# Verify
owui health          # non-zero exit if anything is down
owui tools           # built-ins + MCP-discovered tools
owui models          # what the endpoint offers
owui config          # effective config, secrets masked
```

Config is layered: **env vars > `./owui.json` (project) > `~/.config/owui/config.json` > provider preset > defaults**.

A repository can ship its own `owui.json` to pin a model, `sandbox_dir`, or `cmd_allow`; owui announces it when loaded. Treat it like a `Makefile` — it runs with your permissions.

### Config file options

| Option | Default | Description |
|--------|---------|-------------|
| `provider` | `openwebui` | LLM backend preset. One of `openwebui`, `hetzner`, `openai`, `ollama`, `custom`. |
| `llm_base_url` | *(from preset)* | Override the LLM base URL. |
| `llm_api_key` | *(from preset/env)* | Override the LLM API key. |
| `chat_path` | *(from preset)* | Override the chat-completions path appended to `llm_base_url`. |
| `models_path` | *(from preset)* | Override the models-list path appended to `llm_base_url`. |
| `webui_url`, `webui_api_key` | | *(legacy)* Only consulted when `provider` is `openwebui`. |
| `model` | `llama3.1` | Model sent to the LLM endpoint. |
| `temperature` | `0` (omit) | Sampling temperature; `0` lets the endpoint choose. |
| `max_tokens` | provider preset | Max completion tokens (`0`/unset = preset default; Hetzner = `131072`). |
| `mcp_servers` | `{}` | Named MCP server configurations: `url`, optional `api_key`, optional `disabled`. |
| `terminal_mcp_url`, `terminal_mcp_api_key` | *(empty)* | *(legacy)* Shorthand for the `terminal` entry in `mcp_servers`. Empty by default — MCP is opt-in. |
| `built_in_tools` | `true` | Expose the built-in sandboxed file/command tools. `false` = MCP tools only. |
| `max_tool_rounds` | `15` | Maximum LLM tool-call rounds per request. |
| `tool_timeout` | `120` | Seconds allowed per tool call (built-in and MCP). |
| `request_timeout` | `30` | Minutes allowed per LLM request. |
| `read_limit` | `2000` | Default line budget for `read_file`. |
| `result_limit` | `50000` | Max characters of any tool result sent to the model; larger results are truncated with a note. |
| `approval` | `auto` | `auto` asks before state-changing commands when stdin is a TTY; `ask` always asks (and denies when no TTY); `never` never asks. |
| `sandbox_dir` | current working directory | Sandbox root for built-in file and command tools. |
| `cmd_allow` | built-in allowlist | Commands permitted through `run_command`. Replaces the default allowlist when non-empty. |
| `git_allow` | built-in list | git subcommands permitted through `run_command`. |
| `ip_allow` / `ip_block` | `[]` | IP/CIDR ranges for the built-in tools' network guard (`ip_allow` wins when set). |
| `quiet` / `verbose` | `false` | Suppress banners and warnings / log per-round request metadata. |

Example — Hetzner:

```json
{
  "provider": "hetzner",
  "model": "Qwen/Qwen3.6-35B-A3B-FP8",
  "max_tool_rounds": 15,
  "sandbox_dir": "/path/to/workdir"
}
```

Example — Open WebUI with MCP servers and a tighter command policy:

```json
{
  "webui_url": "http://localhost:3000",
  "webui_api_key": "sk-...",
  "model": "llama3.1",
  "sandbox_dir": "/path/to/workdir",
  "cmd_allow": ["git", "grep", "ls", "mkdir", "pwd", "go", "kukicha"],
  "git_allow": ["status", "diff", "log", "add", "commit"],
  "ip_allow": ["10.0.0.0/8"],
  "mcp_servers": {
    "terminal": { "url": "http://127.0.0.1:9000/mcp" },
    "browser":  { "url": "http://127.0.0.1:9001/mcp", "api_key": "sk-..." },
    "staging":  { "url": "http://127.0.0.1:9002/mcp", "disabled": true }
  }
}
```

## Usage

### Agent mode

```bash
# One-shot
owui "set up a python project with fastapi and write a hello world"

# Pipe context
cat error.log | owui "diagnose and fix this"

# Reference files inline — small text files are expanded into the prompt
owui "review @main.go against @AGENTS.md"

# Plain output for piping: streams text only, no colors, banners, or footer
owui "list installed python packages" --raw | grep torch

# Machine-readable: one JSON event per line on stdout (see "JSON events")
owui "summarise the repo layout" --json

# Answer without touching anything
owui "what does this project do?" --no-tools

# Interactive chat
owui -c
owui -c -S "you are a senior Go developer. be terse."
owui chat                       # same as -c

# Pick up where you left off
owui --continue                 # most recent session
owui --resume <session-id>      # a specific one (see `owui sessions`)
```

Bare `owui` prints help. `--help`, `--version`, and unknown flags behave the way you'd expect (usage errors exit 2).

If an `AGENTS.md` exists in the working directory or at the enclosing git work-tree root, owui loads it into the system prompt as project context. The system prompt also carries an environment block (sandbox root, OS, date, git branch, allowed commands, MCP resources) so the model knows where it is.

Tool activity streams to stderr while the answer streams to stdout:

```
tools: 7 available | sandbox: /home/user/project | model: llama3.1
-> grep_files
   args {"pattern":"TODO"}
<- grep_files main.go:12:// TODO: handle EOF
-> edit_file
   args {"path":"main.go","old_string":"// TODO: handle EOF","new_string":"if err != nil { return err }"}
<- edit_file edited main.go: replaced 1 occurrence(s), 812 -> 834 bytes
The TODO at main.go:12 is now handled...
(2 round(s), 4.1s, 1,842+310 tokens)
```

`-> name` appears the moment the model *starts* emitting a tool call; thinking tokens from reasoning models (Qwen3.6, GLM, DeepSeek-R1) are shown dimmed on stderr so long thinking phases don't look like a hang. Neither ever reaches stdout.

### Interactive chat

```
you> /help
commands: /clear /model [name] /tools /system /save /help /exit
```

| Command | Effect |
|---|---|
| `/exit`, `/quit` | Leave the chat |
| `/clear` | Drop history and start a new session |
| `/model [name]` | Show or switch the model |
| `/tools` | List tool names |
| `/system` | Show the system prompt |
| `/save` | Print how to resume this session |

Anything else starting with `/` is sent to the model as-is (pasted paths are never swallowed). **Ctrl-C cancels the current turn** — the partial answer stays on screen and the chat continues; a second Ctrl-C when nothing is running exits.

### Approvals

By default (`approval: auto`) owui asks before any `run_command` that changes state (`rm`, `mv`, `mkdir`, `git commit`, …) when stdin is a terminal. Read-only commands (`ls`, `grep`, `git status`, `find` without `-delete`/`-exec`, …) and sandboxed file edits never prompt. Headless runs (pipes, foamy) can't answer, so they proceed without prompting.

```bash
owui "clean up the build dir" --ask    # confirm every write/edit/command
owui "clean up the build dir" --yolo   # confirm nothing
```

```bash
allow run_command rm -rf build? [y/N]
```

In `ask` mode with no terminal attached, state-changing tools are **denied** and the model is told why — an explicit refusal rather than a silent allow.

### Inspect

```bash
owui tools [--schema]        # all tools, with source (built-in / mcp:<server>)
owui models
owui health                  # LLM + each MCP server; exit 1 if any fails
owui config                  # effective config, secrets masked
owui sessions                # saved sessions, newest first
owui resources               # MCP resources across servers
owui prompts                 # MCP prompt templates
owui prompt review --run     # render (or run) a server-provided prompt
owui completion bash|zsh|fish
```

Every subcommand accepts `--json` for machine-readable output.

## Flags

| Flag | Short | Description |
|------|-------|-------------|
| `--chat` | `-c` | Interactive chat mode |
| `--model` | `-m` | Override model for this run |
| `--system` | `-S` | System prompt override — literal text or `@path` to a file |
| `--continue` | | Continue the most recent session |
| `--resume` | | Resume a session by id |
| `--raw` | | Stream plain text only — no colors, banners, thinking, or footer |
| `--json` | | Emit JSONL events on stdout (objects for subcommands) |
| `--no-tools` | | Disable every tool for this run |
| `--tools` | | Force tool indicators on stderr even when stdout is not a terminal |
| `--ask` / `--yolo` | | Confirm everything / confirm nothing |
| `--max-rounds` | | Max tool rounds per request |
| `--temperature` | | Sampling temperature |
| `--timeout` | | Per-request timeout, e.g. `10m`, `90s` |
| `--quiet` | `-q` | Suppress banners and warnings |
| `--verbose` | | Log per-round request metadata to stderr |
| `--version` | `-v` | Print version |

## Environment variables

| Variable | Description |
|----------|-------------|
| `OWUI_PROVIDER` | LLM backend preset |
| `OWUI_LLM_BASE_URL`, `OWUI_LLM_API_KEY`, `OWUI_CHAT_PATH`, `OWUI_MODELS_PATH` | Endpoint overrides |
| `OWUI_MODEL` | Default model |
| `OWUI_WEBUI_URL`, `OWUI_WEBUI_API_KEY` | *(legacy)* Open WebUI settings |
| `OWUI_TERMINAL_MCP_URL`, `OWUI_TERMINAL_MCP_API_KEY` | *(legacy)* terminal MCP entry |
| `OWUI_SANDBOX_DIR` | Sandbox root for built-in tools |
| `OWUI_MAX_TOKENS`, `OWUI_MAX_ROUNDS`, `OWUI_TEMPERATURE` | Generation settings |
| `OWUI_TOOL_TIMEOUT`, `OWUI_REQUEST_TIMEOUT` | Seconds per tool call / minutes per request |
| `OWUI_READ_LIMIT`, `OWUI_RESULT_LIMIT` | Context budgets |
| `OWUI_APPROVAL` | `auto` / `ask` / `never` |
| `OWUI_QUIET`, `OWUI_VERBOSE` | Output control |
| `NO_COLOR`, `FORCE_COLOR` | Colour control (standard conventions) |

## JSON events

With `--json`, stdout carries one JSON object per line and nothing else; human-oriented output is suppressed or moved to stderr.

```json
{"type":"session","id":"0193...","model":"llama3.1","tools":7}
{"type":"thinking","delta":"The user wants..."}
{"type":"text","delta":"Here's what I found:"}
{"type":"tool_call","id":"call_1","name":"grep_files","args":"{\"pattern\":\"TODO\"}"}
{"type":"tool_result","id":"call_1","name":"grep_files","ok":true,"result":"main.go:12:// TODO"}
{"type":"approval","kind":"run_command","detail":"rm -rf build","approved":true}
{"type":"usage","prompt":1842,"completion":310,"rounds":2,"seconds":4.1}
{"type":"done","stop":"stop","content":"Here's what I found: ..."}
```

`stop` is `stop` (finished), `length` (hit `max_tokens`), `max_rounds` (ran out of tool rounds — the model's text so far is still in `content`), `interrupted` (Ctrl-C; partial text was already streamed), or `error` (an `error` event follows).

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success (including `--json` runs that hit `max_rounds` — check `done.stop`) |
| `1` | Runtime failure: LLM unreachable/401/429, `health` check failed, interrupted one-shot |
| `2` | Usage error: unknown flag, bad subcommand argument |
| `130` | Chat exited via Ctrl-C at an idle prompt |

## Built-in tools

| Tool | Description |
|------|-------------|
| `read_file` | Read a text file within the sandbox. `offset`/`limit` page through large files (default 2000 lines); binary files are refused. |
| `write_file` | Create or completely overwrite a file within the sandbox. |
| `edit_file` | Replace an exact snippet in an existing file. `old_string` must match verbatim and be unique unless `replace_all` — ambiguous edits fail instead of guessing. |
| `list_dir` | List directory entries (directories end with `/`). |
| `search_files` | Glob for file names, skipping `.git`, `node_modules`, `.venv`, `vendor`, `dist`. Max 200 matches. |
| `grep_files` | Regex search over file contents (uses `rg` when installed, so `.gitignore` is honoured; falls back to `grep -rI`). Max 200 matches. |
| `run_command` | Run an allowlisted command in the sandbox directory — a single binary with explicit arguments, no shell. Bounded by `tool_timeout`; output over 16 MiB is cut off. |

Default command allowlist: `bd cat cp date diff echo find git grep head ls mkdir mv pwd rm sort tail touch uniq wc which`. Override with `cmd_allow`.

Default git subcommand allowlist: `add apply blame branch checkout cherry-pick commit describe diff fetch grep init log ls-files merge mv pull push rebase reset restore rev-parse revert rm show stash status switch tag`. Override with `git_allow`.

Set `"built_in_tools": false` to disable all built-in tools; MCP-provided tools remain available.

### Security

- **Path confinement** — `stdlib/sandbox` uses `os.Root` (kernel-level) so file tools cannot escape the sandbox root, even with symlinks or `..` traversal. `run_command` additionally rejects arguments that resolve outside the sandbox.
- **Command policy** — `run_command` checks the binary allowlist, then `stdlib/shellguard`: git is restricted to the `git_allow` subcommands and rejects `-c`/`--config*`/`--exec-path`/`--*-pack` (which can execute arbitrary programs); `find` rejects `-exec*`, `-ok*`, `-delete`, and `-fprint*`. This closes the common escape hatches through an allowlisted binary, but it is still not a VM boundary — a hostile allowlisted binary could misbehave. For stronger isolation set `built_in_tools: false` and rely on an MCP server you control.
- **Approvals** — state-changing tools pause for confirmation when a terminal is attached (see above).
- **Network guard** — set `ip_allow` or `ip_block` to restrict outbound HTTP from built-in tools via `stdlib/netguard` (includes DNS rebinding protection).
- **Timeouts and caps** — every tool call is bounded by `tool_timeout`; every result is clipped to `result_limit` before it reaches the model.

### Multi-server MCP

```json
{
  "mcp_servers": {
    "terminal": { "url": "http://127.0.0.1:9000/mcp" },
    "browser":  { "url": "http://127.0.0.1:9001/mcp", "api_key": "sk-..." },
    "staging":  { "url": "http://127.0.0.1:9002/mcp", "disabled": true }
  }
}
```

Connections time out after 5 seconds so one hung server can't stall startup. Tools from each server are prefixed with the server name and are available to the LLM automatically; a name collision with a built-in or an earlier server is skipped with a warning rather than silently shadowed. Resources are listed in the system prompt and readable through `read_resource`; prompts are browsable via `owui prompts`.

## Architecture

```
main.kuki          CLI definition (root prompt + subcommands via stdlib/cli) and
                   the chat/tools/models/health/config/configure subcommands
commands.kuki      sessions/resources/prompts/prompt/completion/version subcommands
run.kuki           Agent mode: one-shot runs, interactive chat (slash commands,
                   Ctrl-C per turn), approval gate, system-prompt assembly,
                   @file expansion, friendly error mapping
agent.kuki         Agent loop: LLM → tool calls → bridge dispatch → repeat;
                   streaming, retries, parallel tool calls, result clipping,
                   history compaction, usage totals, partial output on failure
bridge.kuki        Multi-server MCP client — discovers tools/resources/prompts,
                   converts schemas, dispatches CallTool with a timeout,
                   prefixes tool names with the server name
config.kuki        Config loading (env > owui.json > ~/.config/owui/config.json >
                   preset > defaults), provider presets, approval policy
local_tools.kuki    Built-in sandboxed tools — file ops via stdlib/sandbox,
                   shell via stdlib/shell + shellguard, network via netguard
session.kuki       JSONL session persistence under ~/.config/owui/sessions
events.kuki        JSONL event emitter for --json
```

### Development

```bash
kukicha check ./...        # type check (zero warnings expected)
kukicha fmt --check .      # formatting
kukicha test ./...         # unit tests
kukicha build .            # ./owui  (delete ./owui and ./main.go afterwards)
```

## Prerequisites

- An OpenAI-compatible LLM endpoint. Any of:
  - [Open WebUI](https://github.com/open-webui/open-webui) running — `provider: openwebui`
  - [Hetzner Inference API](https://docs.hetzner.com/general/company-and-policy/experiments/inference/) — `provider: hetzner`, key in `HETZNER_VLLM_API_KEY`
  - OpenAI API — `provider: openai`, key in `OPENAI_API_KEY`
  - [Ollama](https://ollama.com) running locally — `provider: ollama`
  - Any other OpenAI-compatible endpoint — `provider: custom` + `llm_base_url`/`chat_path`/`models_path`
- *(optional)* One or more MCP servers. For example, [Open Terminal](https://github.com/open-webui/open-terminal):
  ```bash
  pip install open-terminal[mcp]
  open-terminal mcp --transport streamable-http
  ```
  Without any MCP servers, the built-in sandboxed tools are still available.
- *(optional)* [`ripgrep`](https://github.com/BurntSushi/ripgrep) on PATH makes `grep_files` faster and `.gitignore`-aware.

## License

MIT
