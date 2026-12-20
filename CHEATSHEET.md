# Claude Certified Architect (CCAR-F) Cheatsheet

High-frequency patterns, MCP conventions, and Claude Code rules for **Anthropic CCAR-F**.

## 1. Agentic Architecture Patterns

| Pattern | When to Use | Key Tradeoff |
| :--- | :--- | :--- |
| Single agent loop | Bounded task with 2-6 focused tools | Simple, low latency, context stays linear |
| Coordinator + specialized subagents | Broad research, parallel file/module edits, noisy tool outputs | Isolates context per subagent; needs explicit task contracts |
| Staged pipeline + verification pass | Extraction, compliance review, code generation with strict criteria | Higher token cost, much lower omission/hallucination rate |
| Human-in-the-loop escalation | Destructive actions, policy limits, explicit user request | Adds wait time; preserves safety and customer trust |

## 2. MCP Tool Design Rules

- **Tool descriptions are part of the prompt**: State exact input constraints, side effects, and when NOT to call a tool.
- **Error signaling**: Return actionable error text with `isError: true` for expected failures (not found, validation, rate limit). Reserve thrown exceptions for fatal transport crashes.
- **Least privilege**: Split read-only lookup tools from write/destructive tools so confirmation gates or hooks can govern mutations independently.
- **Bounded outputs**: Paginate or filter server-side so one tool call does not blow up the model's context window.

## 3. Claude Code Configuration Hierarchy

- **Project instructions (`CLAUDE.md`)**: Shared repo architecture, build/test commands, style rules committed to Git.
- **Local overrides (`CLAUDE.local.md`)**: Personal environment settings kept out of version control.
- **Hooks (`PreToolUse`, `PostToolUse`, `Stop`)**: Deterministic shell/script enforcement (formatting, secret checks, blocked commands) that cannot be bypassed by prompt drift.
- **Headless / CI mode (`-p`)**: Non-interactive execution with explicit allowed tools and structured JSON output for automated PR reviews and checks.

## 4. Structured Output & Reliability

- **Enforce schemas with `tool_use`**: Prefer typed tool schemas over fragile regex parsing on Markdown.
- **Avoid truncation by partitioning**: Split 30+ file diffs or huge document sets into bounded chunks and merge outputs deterministically.
- **Prompt caching**: Place stable system instructions, schemas, and shared reference docs at the prefix so repeated calls reuse cached tokens.
- **Executable oracles**: Pair code generation with real unit tests/linters so failures become unambiguous corrective signals.
