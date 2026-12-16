---
name: codex-worker
description: >-
  Use this skill when delegating focused coding, refactoring, debugging, code review,
  or isolated execution subtasks to the local OpenAI Codex CLI (`codex exec`),
  including running role-based "employee" workers in parallel or isolated worktrees.
---

# Codex Worker

Delegate well-scoped execution tasks to OpenAI Codex CLI (`codex exec`) while keeping Antigravity as the Tech Lead / Coordinator who sets goals, supplies first-hand inputs, defines self-verifiable acceptance criteria, and independently verifies results.

## When to Use

- The user explicitly asks to hand a task off to Codex.
- A task is a self-contained implementation, refactor, test-writing, or code-review unit with clear inputs and acceptance criteria.
- You want to spin up one or more role-based "employee" workers (e.g., reviewer, test writer, bug fixer) in parallel.

## Steps

### 1. Preflight Check

Verify `codex` is installed (only needed once per session):
```powershell
codex --version
```
If `codex` is missing, inform the user and offer to install it via `npm install -g @openai/codex` with the user's approval. If `codex` fails due to authentication, ask the user to run `codex login` in their terminal (or configure `OPENAI_API_KEY`).

### 2. Formulate a Senior-Engineer Task Brief (Not Micromanagement!)

Treat Codex as a capable specialist employee, not a dumb macro:
1. **Pick the right model & reasoning effort**: Don't blindly leave complex tasks on weak defaults—use the appropriate `-p <profile>` or pass `-m <available_model>` with a supported reasoning effort for the task.
2. **Give first-hand context**: Point directly to source specs/files, and **always attach reference images, UI screenshots, plots, or diagrams via `-i "<image_path>"`** instead of describing visuals secondhand in text.
3. **Define goals, boundaries & autonomy**: State the desired outcome, architectural constraints, and out-of-bounds files—avoid micromanaging guessed coordinates or brittle implementation details.
4. **Define a self-verifiable Definition of Done (DoD)**: Never stop at "compile/build passes". Require the worker to run real tests, multi-angle visual renders, or explicit checklist verification and fix defects before handing off.

### 3. Execute via `codex exec`

Use authorized network access for the CLI and keep the requested sandbox for each role. If an operation is blocked, report it and request only the access needed.

**Important (Windows / PowerShell)**: Use `$OutputEncoding = [System.Text.UTF8Encoding]::new($false)` for UTF-8 pipes, read the prompt with `Get-Content -Encoding UTF8 -Raw` and pass it via stdin (`-`).
```powershell
Get-Content -Encoding UTF8 -Raw "<prompt_file>" | codex exec -s workspace-write -C "<workspace_path>" -o "<output_file>" -
```
(Attach reference images/screenshots with `-i "<image_path>"`.)

Choose the appropriate mode:

- **Read-only audit / review / analysis**:
  ```powershell
  Get-Content -Encoding UTF8 -Raw "<prompt_file>" | codex exec -s read-only -C "<workspace_path>" -o "<output_file>" -
  ```
- **Workspace edits (single worker)**:
  ```powershell
  Get-Content -Encoding UTF8 -Raw "<prompt_file>" | codex exec -s workspace-write -C "<workspace_path>" -o "<output_file>" -
  ```
- **Continue the same task with full context (resume)**:
  ```powershell
  Get-Content -Encoding UTF8 -Raw "<followup_prompt_file>" | codex exec resume "<session_id>" -o "<output_file>" -
  ```
- **Parallel / isolated worker (Git repo)**:
  Add `--worktree` so the worker runs in an isolated temporary Git worktree without colliding with other workers:
  ```powershell
  Get-Content -Encoding UTF8 -Raw "<prompt_file>" | codex exec --worktree -s workspace-write -C "<workspace_path>" -o "<output_file>" -
  ```
- **Named profile** (standalone `<name>.config.toml` in the Codex home directory, by default `~/.codex/`, layered over the base configuration):
  Add `-p <profile_name>`.

### 4. Independently Verify and Report

1. Read `<output_file>` (from `-o`), inspect Codex's verification artifacts (screenshots, test logs) and `git status` / `git diff` to confirm scope and quality.
2. Never trust claims blindly—run critical verifications or multi-angle visual checks yourself before presenting to the user.
3. Summarize what Codex did, what was verified, and any remaining items clearly in natural language.
