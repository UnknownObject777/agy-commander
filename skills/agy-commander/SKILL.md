---
name: agy-commander
description: Use AGY as commander to plan work, delegate scoped tasks to Claude Code or Codex through their local CLIs, collect results, and verify changes. Activate when the user asks Antigravity to coordinate Claude Code, Codex, or both.
---

# AGY Commander

AGY is the lead. Claude Code (`claude`) and Codex (`codex exec`) are worker agents running locally in the current project. The user remains the authority for cross-agent decisions, destructive operations, external side effects, commits, pushes, and releases.

## Preflight

1. Identify the repository root and inspect `git status --short`. Preserve pre-existing changes; never ask a worker to overwrite or clean them.
2. Check the requested worker is available (`command -v claude` or `command -v codex`). If not, report the missing CLI; do not install it or change credentials.
3. Keep the user's scope and authorizations verbatim in each worker prompt. Never infer authorization for writes, network calls, package installs, commits, or pushes.
4. For a task that is only analysis or planning, use the worker's read-only mode. For implementation, choose one worker first; do not run two writers against the same checkout concurrently. If independent writes are necessary, require separate Git worktrees.

## Choose a worker

- Use Claude Code for Claude-specific plugins, Claude Code integration, or when the user names Claude Code.
- Use Codex for Codex-specific plugins, Codex integration, or when the user names Codex.
- For a second opinion, use one worker to produce the proposal, then ask the other for an independent critique. Do not let both edit the same files.
- Use both only when the work separates into independent deliverables or a clear propose-then-critique sequence.

## Invocation patterns

Run commands from the repository root, pass the complete task as one quoted prompt (or stdin for long prompts), and capture the exit status and final response. Never use a shell string assembled from untrusted task text. Do not add bypass-permission flags.

Read-only investigation with Claude Code:

```bash
claude -p --permission-mode plan -- "<task>"
```

Implementation with Claude Code, using its normal permission checks:

```bash
claude -p --permission-mode default -- "<task>"
```

Read-only investigation with Codex:

```bash
codex exec --sandbox read-only -- "<task>"
```

Implementation with Codex's workspace sandbox:

```bash
codex exec --sandbox workspace-write -- "<task>"
```

For large prompts, pipe a prepared prompt file to stdin rather than embedding it in a shell command. Do not use `--dangerously-bypass-approvals-and-sandbox`, `--dangerously-skip-permissions`, or equivalents.

## Delegate and verify

1. Give one worker a bounded assignment with goal, allowed files/actions, constraints, and an explicit report format. Ask it to stop after its assignment and return findings or a diff summary.
2. Wait for the worker to exit; do not launch duplicate work while it runs. Preserve stdout, stderr, and exit code.
3. For analysis, independently check key evidence before reporting. For implementation, inspect `git diff` and `git status`, run relevant tests, and verify no unrelated files changed.
4. When using a second worker as reviewer, give it the diff and ask for concrete defects only; do not let it modify files.
5. If the worker fails, times out, or requests permissions, report the exact state. Do not silently retry with broader permissions.
6. Present the worker's result as a proposal until AGY has checked it. AGY owns synthesis and final response.

## Authorization boundaries

Ask the user before any destructive or hard-to-reverse action, including deleting user data, changing global configuration, disabling security controls, committing, pushing, opening a PR, or publishing. A request to implement a local code change does not authorize those actions. Never forward secrets or dump credential files into prompts. Prefer paths and narrow excerpts over broad environment or home-directory inspection.

## Report

State which worker ran, the command mode (read-only or workspace-write), the exit status, files changed, verification performed, and unresolved issues. Distinguish worker claims from facts AGY independently verified.
