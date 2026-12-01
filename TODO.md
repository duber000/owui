# TODO

## Done recently

- Real CLI plumbing (`--help`, `--version`, subcommands, usage errors, exit codes).
- `edit_file`, line-limited `read_file`, binary refusal, capped search results, `.gitignore`-aware grep.
- Timeouts on MCP connects, MCP tool calls, and `run_command`; output caps on commands and tool results.
- Approval gate (`--ask` / `--yolo` / `approval` config), `shellguard` subcommand policy.
- Sessions (`--continue` / `--resume`), `--json` JSONL events, usage footers, Ctrl-C handling.
- MCP resources (`read_resource`) and prompts (`owui prompts`, `owui prompt <name>`).
- Project config (`./owui.json`), `@file` prompt references, AGENTS.md walk-up to the git root.

## Next

### Agent quality
- **Context budget accounting.** Track prompt size per round (from `usage.prompt_tokens`) and compact *before* sending when the next request would approach the model's context window, instead of only eliding old tool results by count.
- **Streaming tool-call arguments.** Surface `llm.ToolCallArgs` deltas so long argument streams (big `write_file` payloads) show progress instead of a stalled `-> name` line.
- **Finish-reason awareness for reasoning models.** When `stop=length` on a thinking model, offer a one-key "continue" that re-sends with a larger budget.
- **Typed tool errors.** Return `{error, kind}` to the model for `denied`/`timeout`/`not-found` so it can branch without parsing prose.

### Integrations
- **Hooks.** `PreToolCall` / `PostToolCall` user hooks (command lines in config) so a repo can lint after every `edit_file` or block writes to protected paths.
- **Multimodal input.** `chat.Message.Content` is `any`; accept `@image.png` as an image content block for vision-capable models.
- **ACP / agentevent output.** Emit `stdlib/agentevent`-shaped events (goose / claude-code / opencode) in addition to the native JSONL so existing dashboards can consume owui runs.
- **Prompts as slash commands.** `/prompt <server>_<name>` inside chat to run an MCP prompt template mid-conversation.

### Polish
- Readline history (↑/↓) and multi-line input in chat — needs a line editor beyond `input.ReadLine`.
- Markdown rendering of model output in the terminal (glow-style) when stdout is a TTY.
- `--dry-run` for `run_command`: print what would execute without running it.
- Fuzzy model picker in `owui configure` (search `owui models` output).
