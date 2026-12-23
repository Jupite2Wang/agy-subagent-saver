# agy-subagent-saver

**English** | [中文](README_CN.md)

A zero-dependency `SKILL.md` ruleset for frugal sub-agent orchestration.  
Works with **Google Antigravity (AGY)**, **Gemini CLI**, **Claude Code**, and other AI coding tools that support Skills or project rules.

> Instead of telling you to avoid agents, it treats sub-agents as lightweight, short-lived, narrow-scoped specialists—cutting down on duplicate context loading and retry loops.

## Why Sub-agents Burn Quota

Most wasted quota rarely comes from doing extra actual work. It usually comes from:
1. **Duplicate repo scans**: Multiple sub-agents traversing the entire codebase separately.
2. **Context bloat**: Sub-agents inheriting full conversation history, or dumping huge logs and raw code back into the main session.
3. **Retry loops**: Failing tests triggering a dozen blind fix attempts that quietly drain your 5-hour or weekly quota.
4. **Over-parallelization**: Splitting tightly coupled tasks across multiple sub-agents, causing conflicts and rework.

## Core Rules

- **Skip sub-agents when unnecessary**: Handle single-file edits and tightly coupled debugging directly in the main session.
- **Scout first, execute second**: For multi-file tasks, dispatch at most **1 read-only scout** to return file paths, function names, and line numbers before coding begins.
- **Lightweight models & narrow scope**: Use lighter models and lower thinking effort for execution tasks. Restrict sub-agents to explicit file/directory allowlists and never pass full chat history.
- **Cap concurrency**: Run no more than **2–3 sub-agents** in parallel, and only for truly independent subtasks.
- **2-strike circuit breaker**: Stop after **2 failed fix attempts** on the same error and report a concise summary back to the main agent.
- **Minimal reporting**: Return only a list of modified files, **3–5 bullet points** summarizing changes, and verification results. Write long logs to a temp file instead of pasting them into chat.

## How It Compares

| Approach | Primary Focus | Setup |
| :--- | :--- | :--- |
| **This project (`SKILL.md`)** | **Sub-agent orchestration discipline, concurrency limits & retry guardrails** | Zero dependencies |
| Terse-output skills (e.g., `caveman`) | Shorter model replies | Zero dependencies |
| Code-indexing MCPs (e.g., `tokensave-cli`) | Symbol-level code lookup instead of reading whole files | CLI / MCP setup required |

> **Recommended setup**: Use this skill on its own for small projects. For medium-to-large multi-file repos, pair it with a lightweight code-indexing MCP to replace manual scouting.

## Quick Start

### Option 1: Import as a Skill
Drop `SKILL.md` into your tool's skills directory (e.g., Antigravity or any agent supporting the `SKILL.md` format) to trigger it automatically during multi-agent workflows.

### Option 2: Paste into Project Rules
Copy the **Core Rules** section into `GEMINI.md`, `AGENTS.md`, or `CLAUDE.md` at the root of your repository.

### Option 3: One-off Prompt
Copy the single-task dispatch template or read-only scout prompt from the bottom of `SKILL.md` and paste it directly into your session.

## Notes

This is a **soft prompt-level guardrail**, not a hard tool-level interceptor. It works best alongside sensible context hygiene (starting fresh sessions with a brief `HANDOFF.md` when conversations get long).

## License

MIT
