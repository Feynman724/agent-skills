# Auditing, Pruning, and Cross-Tool Mechanics

Read this reference when tightening an existing `AGENTS.md` / `CLAUDE.md`, cleaning up an auto-generated `/init` file, or reconciling multiple agent tools.

---

## 1. Cold-Start Surgery (Fixing Auto-Generated `/init` Drafts)

Auto-generated context files typically bloat to 300–600 lines of repo narration that hurts accuracy and inflates inference cost. Apply a **70% cut** before committing:

1. **Delete repo narration**: remove prose summaries of folders, tech-stack explanations of standard frameworks, and copies of `package.json` / `pyproject.toml` scripts that are already obvious.
2. **Delete style prose**: move formatting, naming, and import rules into linter configs (`ruff`, `eslint`, `prettier`, `biome`, `rustfmt`).
3. **Delete no-op platitudes**: cut every sentence that does not change default model behavior (*"write modular code"*, *"handle edge cases"*, *"be thorough"*). Delete the full sentence rather than trimming words.
4. **Extract conditional sections**: move any rule relevant to < 50% of tasks into `docs/<topic>.md` or `.claude/rules/<topic>.md`, leaving a single branch-triggered pointer line in root `AGENTS.md`.
5. **Verify every command**: run or cross-check each remaining CLI command to ensure exact flags and non-interactive exit.

---

## 2. Failure-Log Evolution (Living Maintenance)

When an agent makes a repeatable mistake during a session, route the fix using this decision tree instead of blindly appending paragraphs to `AGENTS.md`:

| Observed Failure | Correct Intervention | Example |
| --- | --- | --- |
| Agent ran a destructive or forbidden command | **Hook / `permissions.deny` / Git hook** | Blocked `git push --force`, blocked `.env` reads |
| Agent violated formatting or lint conventions | **Linter / Formatter + CI check** | Unused imports, quote style, type annotations |
| Agent skipped steps in a multi-step procedure | **`SKILL.md` / custom command** | Release checklist, DB migration workflow |
| Agent broke a convention local to one module | **Nested `AGENTS.md` or `.claude/rules/`** | `services/billing/` stores money in integer cents |
| Agent misguessed a repo-wide command, version quirk, or recurring trap | **Add 1–2 concise lines to root `AGENTS.md`** | *"Run tests via `uv run pytest -m 'not slow'`"* |

---

## 3. Periodic Anti-Sediment Audit (Every 2–4 Weeks or After Refactors)

Without active pruning, instruction files accumulate **sediment** — stale overrides layered on top of outdated rules because adding feels safe and deleting feels risky. Run this 4-point audit:

1. **Line-budget check**: root `AGENTS.md` > 150 lines (> 100 for monorepos)? Push branch-specific details behind `docs/` pointers.
2. **Override collapse**: if a later bullet overrides an earlier ruling (*"2026-12-05 override: ignore rule above"*), delete the obsolete rule and keep only the live truth.
3. **Dead-pointer check**: confirm every referenced file path and CLI command still exists and executes cleanly.
4. **Model-upgrade ablation**: after upgrading to a stronger frontier model, drop crutch instructions that the newer model already satisfies by default; validate empirically by running real tasks without them.

---

## 4. Cross-Tool Compatibility Matrix

Keep **`AGENTS.md`** as the single source of truth to avoid split-brain drift across editors and CLIs:

| File / Mechanism | Supported By | Role |
| --- | --- | --- |
| `AGENTS.md` (root & nested) | OpenAI Codex, GitHub Copilot, Cursor, Windsurf, Gemini CLI, Antigravity, newer Claude Code | Canonical cross-tool project map and invariants |
| `CLAUDE.md` containing `@AGENTS.md` | Claude Code | Zero-drift bridge shim (+ optional Claude-only overrides below `@AGENTS.md`). Note: `@import` eagerly loads the target into context — use it for organization/bridging, not token savings |
| `ln -s AGENTS.md CLAUDE.md` | macOS / Linux repos | Alternative zero-drift bridge (avoid on Windows repos without symlink support; prefer `@AGENTS.md`) |
| `CLAUDE.local.md` (gitignored) | Claude Code | Personal machine-specific overrides kept out of shared git history |
| `.claude/rules/*.md` | Claude Code | Path-scoped modular rules loaded only when matching `paths` globs are touched |
| Auto-Memory (`MEMORY.md`) | Claude Code | Agent-authored session learnings (distinct from human-authored `AGENTS.md` contracts) |
