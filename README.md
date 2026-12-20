# Claude Certified Architect - Foundations (CCAR-F) Study Guide

Focused exam notes, domain weights, and architecture patterns for the **Anthropic Claude Certified Architect - Foundations (`CCAR-F`)** certification.

> Benchmarking your readiness? Try **[20 free CCAR-F practice questions on PassIT](https://passitstudy.com/en/demo/anthropic_ccar_f/#demo)** (no sign-up, instant explanations and domain score breakdown). Also available in [Spanish](https://passitstudy.com/certifications/anthropic_ccar_f/) and [Portuguese](https://passitstudy.com/pt-br/certifications/anthropic_ccar_f/).

## Exam Snapshot

| Field | Details |
| :--- | :--- |
| Exam | Claude Certified Architect - Foundations (`CCAR-F`) |
| Questions | 60 |
| Time limit | 120 minutes |
| Passing score | 72% |
| Official overview | [claude.com/resources/articles/four-role-based-claude-certifications](https://claude.com/resources/articles/four-role-based-claude-certifications) |

## Domain Weights

Agentic architecture and Claude Code workflows together account for nearly half the exam. Prioritize multi-step orchestration, MCP tool error handling, and reliable structured outputs over generic prompt tips.

| Domain | Weight | Focus Areas |
| :--- | :---: | :--- |
| Agentic Architecture & Orchestration | 27% | Agent loops, subagent delegation, coordinator/worker patterns, human escalation, state handoff |
| Claude Code Configuration & Workflows | 20% | `CLAUDE.md` hierarchy, hooks, custom commands, skills, CI/CD headless mode, permissions |
| Prompt Engineering & Structured Output | 20% | `tool_use` JSON schemas, partitioning large outputs, prompt caching, batch processing, few-shot grounding |
| Tool Design & MCP Integration | 18% | Model Context Protocol servers/resources/tools, `isError: true` semantics, least-privilege tool scoping |
| Context Management & Reliability | 15% | Context budgets, compaction, verification passes, deterministic evaluation oracles, provenance |

See [CHEATSHEET.md](./CHEATSHEET.md) for quick reference patterns covering MCP, `CLAUDE.md`, hooks, and structured output reliability.

## High-Yield Topics for CCAR-F

1. **MCP tool error signaling**: Return expected backend failures in the tool result with `isError: true` and a clear message so the agent can recover inside its reasoning loop instead of crashing the runtime.
2. **Partitioning to prevent JSON truncation**: When `tool_use` outputs hit `max_tokens` on large inputs (such as a 30-file PR), split the work across scoped calls and merge the arrays rather than loosening schemas or raising limits blindly.
3. **Explicit human escalation**: When a user explicitly demands a human agent or hits a policy boundary, invoke the escalation tool right away with conversation context instead of stalling with extra turns.
4. **Configuration layering in Claude Code**: Understand how enterprise policy, project `CLAUDE.md`, local `CLAUDE.local.md`, and modular rules compose without duplicating instructions.
5. **Verification passes over single-shot generation**: Use executable tests, schema validators, or targeted re-extraction passes to turn vague quality goals into concrete feedback signals.

## Quick Self-Check Questions

### 1. Handling Truncated `tool_use` Output in CI/CD
Your automated PR review calls the Claude API using `tool_use` with a `report_findings` tool returning a JSON array. On large PRs touching over 30 files, the output hits `max_tokens` mid-JSON and breaks the parser. What is the most effective fix?

- A) Split the review into multiple API calls analyzing subsets of changed files, then merge the resulting findings arrays
- B) Raise `max_tokens` to the model maximum and ask Claude to keep descriptions under 50 words
- C) Switch from `tool_use` to prompting Claude for a Markdown bullet list
- D) Retry truncated responses while filtering only critical findings

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A.**

Output truncation happens because finding volume scales with PR size. Partitioning input files bounds each response predictably and keeps strict `tool_use` schema guarantees intact once merged. Raising `max_tokens` still fails on larger diffs, and dropping `tool_use` loses schema validation.

</details>

### 2. Reporting Expected Errors from an MCP Tool
Your `lookup_order` MCP tool occasionally encounters expected backend errors such as "Order not found" or temporary database timeouts. How should the tool report them to the agent?

- A) Return the error text in the tool-result content with `isError` set to `true`
- B) Return a normal success payload containing a `status` field
- C) Swallow the error server-side and return an empty string
- D) Throw an unhandled exception from the tool handler

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A.**

MCP tools communicate recoverable operational errors by returning descriptive tool-result content flagged with `isError: true`. That keeps the model inside its reasoning loop so it can retry, ask the user for another order ID, or fall back cleanly.

</details>

### 3. Immediate Escalation Policy
A frustrated customer writes: "I explained this twice already and nothing is fixed. I want to talk to a real person NOW." The agent has not yet called any account lookup tools. What should it do?

- A) Explain how fast the AI can solve it and escalate only if asked again
- B) Call `get_customer` and `lookup_order` first, then escalate
- C) Call `escalate_to_human` right away with the conversation history
- D) Ask one clarifying question to identify the issue before escalating

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C.**

When a user explicitly requests human support, honoring that request immediately avoids friction and respects policy boundaries. Passing conversation history gives the human agent full context without delaying escalation.

</details>

## Suggested 2-Week Study Plan

- **Days 1-3**: Agentic loops, subagents, coordinator patterns, and escalation boundaries (27%).
- **Days 4-6**: Claude Code configuration (`CLAUDE.md`, hooks, permissions, headless CI runs).
- **Days 7-9**: Prompt engineering, `tool_use` strict schemas, prompt caching, and batch APIs.
- **Days 10-11**: MCP servers, tool descriptions, error semantics (`isError`), and security boundaries.
- **Days 12-14**: Context management, compaction, verification oracles, and timed 60-question mocks.

## Practice More

- Explained sample questions (no sign-up): **[Read CCAR-F practice questions](https://passitstudy.com/en/certifications/anthropic_ccar_f/practice/)** ([ES](https://passitstudy.com/certifications/anthropic_ccar_f/practice/) | [PT-BR](https://passitstudy.com/pt-br/certifications/anthropic_ccar_f/practice/))
- Free 20-question timed mock exam: **[Start free CCAR-F practice exam](https://passitstudy.com/en/demo/anthropic_ccar_f/#demo)**
- Full CCAR-F blueprint and study pack (1,761 explained questions, flashcards, cheatsheet, and guide in EN/ES/PT, €2.99 one-time for this certification): **[PassIT CCAR-F page](https://passitstudy.com/en/certifications/anthropic_ccar_f/)**

## Related Free Study Guides

[IAPP AIGP](https://github.com/jsaproject/iapp-aigp-study-guide) · [Microsoft AI-103](https://github.com/jsaproject/azure-ai-103-study-guide) · [AWS AIF-C01](https://github.com/jsaproject/aws-aif-c01-study-guide) · [AWS AIP-C01](https://github.com/jsaproject/aws-aip-c01-study-guide) · [Google Cloud Generative AI Leader](https://github.com/jsaproject/gcp-generative-ai-leader-study-guide) · [NVIDIA NCA-GENL](https://github.com/jsaproject/nvidia-nca-genl-study-guide) · [Zabbix 7.0 ZCP](https://github.com/jsaproject/zabbix-7-zcp-study-guide)
