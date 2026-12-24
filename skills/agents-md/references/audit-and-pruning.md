# Auditing, Pruning, and Cross-Tool Mechanics

Read this reference when tightening an existing `AGENTS.md` / `CLAUDE.md`, cleaning up an auto-generated `/init` file, or reconciling multiple agent tools.

---

## 1. Cold-Start Surgery (Fixing Auto-Generated `/init` Drafts)

Check each instruction against a task or a failure it prevents. Keep necessary exceptions even when the file is already long. Avoid deleting to a fixed percentage.

1. **Delete repo narration**: remove prose summaries of folders, tech-stack explanations of standard frameworks, and copies of `package.json` / `pyproject.toml` scripts that are already obvious.
2. **Delete style prose**: move formatting, naming, and import rules into linter configs (`ruff`, `eslint`, `prettier`, `biome`, `rustfmt`).
3. **Delete no-op platitudes**: cut every sentence that does not change default model behavior (*"write modular code"*, *"handle edge cases"*, *"be thorough"*). Delete the full sentence rather than trimming words.
4. **Extract conditional sections**: move workflow-specific material into `docs/<topic>.md` or `.claude/rules/<topic>.md`, leaving a single branch-triggered pointer line in root `AGENTS.md`.
5. **Verify every command**: run safe checks and inspect other commands for working directory, exact flags and non-interactive exit.
6. **Test the result**: if a task found stale code, noisy paths or an old baseline, use the [workspace checks](workspace-design.md). Record the paths found and missed, plus the effect on verification. Separate retrieval measurements from task success.

---

## 2. Failure-Log Evolution (Living Maintenance)

When an agent makes a repeatable mistake during a session, route the fix using this decision tree instead of blindly appending paragraphs to `AGENTS.md`:

| Observed Failure | Correct Intervention | Example |
| --- | --- | --- |
| Agent ran a destructive or forbidden command | **Hook / `permissions.deny` / Git hook** | Blocked `git push --force`, blocked `.env` reads |
| Agent violated formatting or lint conventions | **Linter / Formatter + CI check** | Unused imports, quote style, type annotations |
| Agent skipped steps in a multi-step procedure | **`SKILL.md` / custom command** | Release checklist, DB migration workflow |
| Agent broke a convention local to one module | **Nested `AGENTS.md` (+ `CLAUDE.md` shim) or `.claude/rules/`** | `services/billing/` stores money in integer cents |
| Agent misguessed a repo-wide command, version quirk, or recurring trap | **Add 1–2 concise lines to root `AGENTS.md`** | *"Run tests via `uv run pytest -m 'not slow'`"* |

---

## 3. Periodic Anti-Sediment Audit (Every 2–4 Weeks or After Refactors)

Without active pruning, instruction files accumulate **sediment** — stale overrides layered on top of outdated rules because adding feels safe and deleting feels risky. Run this 4-point audit:

1. **Scope check**: move branch-specific details behind conditional pointers if the entry file makes unrelated tasks load them. Verify those pointers from the actual working directory.
2. **Override collapse**: if a later bullet overrides an earlier ruling (*"2026-12-05 override: ignore rule above"*), delete the obsolete rule and keep only the live truth.
3. **Staleness check**: confirm every referenced file path and CLI command still exists and executes cleanly, and move any status, count, or "currently doing X" line out to the state file. Agents act on stale lines as if they were true.
4. **Model-upgrade ablation**: after upgrading to a stronger frontier model, drop crutch instructions that the newer model already satisfies by default; validate empirically by running real tasks without them.

---

## 4. Cross-Tool Loading Behavior

Keep **`AGENTS.md`** as the single source of truth. Tools discover it differently, and a wrong assumption fails silently. Claude Code, Codex, and Gemini CLI rows were checked against vendor docs on 2026-12-21; re-check when a tool changes.

| Tool | Reads by default | Details that matter |
| --- | --- | --- |
| **Codex** | `AGENTS.md` | Concatenates one file per directory from the Git root down to the working directory; later (nearer) files win. `AGENTS.override.md` replaces `AGENTS.md` in its directory. Stops adding files at `project_doc_max_bytes` (32 KiB combined by default), so the nearest, most specific files are lost first |
| **Claude Code** | `CLAUDE.md` | Reads `AGENTS.md` directly only on v2.1.277+ and only when no `CLAUDE.md`, `.claude/CLAUDE.md`, or `CLAUDE.local.md` exists in the working directory or above. Never reads `AGENTS.override.md`. Loads subdirectory files when it touches a file there |
| **Gemini CLI** | `GEMINI.md` | Set `context.fileName` to a list that includes `AGENTS.md` in `settings.json` |
| **Others** (Cursor, Copilot, Windsurf, Antigravity) | Check current docs | Confirm by asking the agent which instruction files are active |

### Claude Code traps

1. **Root shim hides nested files.** Once a root `CLAUDE.md` exists, a nested `AGENTS.md` is no longer loaded on its own. Put a `CLAUDE.md` containing `@AGENTS.md` beside each nested `AGENTS.md`.
2. **`CLAUDE.local.md` alone hides `AGENTS.md`.** In a repo with no `CLAUDE.md`, adding a personal `CLAUDE.local.md` stops `AGENTS.md` from loading. Add the shim, or set *Project instructions* to `claude-md-and-agents-md` in `/config`.
3. **Prose is not an import.** "See AGENTS.md" loads nothing until the agent opens the file; write `@AGENTS.md`.
4. **Imports do not save context.** `@path` loads eagerly, resolves relative to the importing file, and nests at most four hops. To save context, use nested files or path-scoped rules.

### Mechanisms

| File / Mechanism | Role |
| --- | --- |
| `CLAUDE.md` containing `@AGENTS.md` | Preferred bridge; Claude-only instructions go below the import |
| `ln -s AGENTS.md CLAUDE.md` | Alternative when there is no Claude-only content. Claude's Edit/Write tools refuse to write through the link, and Windows clones may not create it |
| `CLAUDE.local.md` (gitignored) | Personal, machine-specific overrides; exists only in the worktree where it was created |
| `.claude/rules/*.md` with `paths:` | Loads only when matching files are touched. Without `paths:`, a rule loads every session |
| Auto memory (`MEMORY.md`) | Personal preferences and agent learnings. Project facts belong in the repo |
