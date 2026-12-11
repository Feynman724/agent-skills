---
name: agents-md
description: Author, audit, refactor, or prune AGENTS.md and CLAUDE.md files across software, monorepo, library/CLI, scientific research, and multi-agent harness repos. Use when bootstrapping a repo's agent instructions, tightening a bloated CLAUDE.md/AGENTS.md, routing rules across hooks/skills/docs, or isolating harness-design and execution sandboxes.
---

# AGENTS.md Authoring & Maintenance

Treat `AGENTS.md` as a **navigation map and failure log**, never a 1,000-page manual.

- **Attention budget**: Frontier models reliably track ~150–200 instructions total, and the host harness spends ~50 before your file loads. Target **60–150 lines** for a root `AGENTS.md` (**≤ 100 lines** in a monorepo).
- **Empirical baseline**: Bloated auto-generated `/init` files degrade task pass rates and add 20%+ token cost; concise passive indexes in `AGENTS.md` outperform unprompted on-demand skill lookup; natural-language rules remain advisory and never replace mechanical enforcement.
- **Single source of truth**: Maintain `AGENTS.md` as the cross-tool canonical file (`Codex`, `Cursor`, `Copilot`, `Windsurf`, `Gemini CLI`, `Antigravity`). When using Claude Code, keep a minimal `CLAUDE.md` containing `@AGENTS.md` (plus any Claude-only overrides) and put personal overrides in gitignored `CLAUDE.local.md`.

## Workflow

### Step 1: Inspect the environment and classify the repo

Inspect the repository before writing a word:
- Build, test, lint, and package manifests (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, CI workflows).
- Top-level layout and any existing `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.cursor/`, or `docs/` files.

Classify the repository into its primary archetype:
- **A. App / Fullstack** (single product web, backend, or mobile codebase)
- **B. Monorepo** (multiple packages, services, or tech stacks)
- **C. Library / SDK / CLI** (published contract with external consumers)
- **D. Long-Horizon Research / ML / AI4Science** (multi-session exploration, experiments, literature, remote compute)
- **E. Multi-Agent / Harness R&D** (building and benchmarking an agent framework itself)

**Done when**: you have verified stack versions, exact non-interactive build/test/lint commands, and the repo archetype.

### Step 2: Route every candidate rule to the right layer

Do not dump everything into root `AGENTS.md`. Place each rule at the narrowest layer that enforces it:

| Rule / Knowledge Type | Destination | Why |
| --- | --- | --- |
| Zero-exception guardrail (no force-push, no `.env` reads, mandatory typecheck gate) | **Hooks / `permissions.deny` / CI** | `AGENTS.md` is advisory; hard boundaries must fail mechanically |
| Code formatting, import sorting, style lints | **Linter / Formatter config** | LLMs mimic nearby code; deterministic tools enforce style at zero token cost |
| Multi-step repeatable workflow (release, migration, audit) | **`SKILL.md` / slash command** | Load procedural steps only when invoked |
| Directory- or file-type-specific conventions | **Nested `AGENTS.md` or `.claude/rules/`** | Avoid polluting unrelated tasks with local rules |
| Dynamic directions, current progress, deep specs, runbooks | **`STATE.md` or `docs/*.md` behind a pointer** | Prevent context rot and keep root legible |
| Always-needed map, exact commands, repo-wide gotchas & invariants | **Root `AGENTS.md`** | High-signal passive context needed on every turn |

**Done when**: every candidate rule is assigned to one layer with zero duplication across layers.

### Step 3: Load only the matching reference

Read only the reference file that matches your branch:
- **Archetypes A, B, or C** (App/Fullstack, Monorepo, Library/SDK/CLI) → read [`references/engineering-templates.md`](references/engineering-templates.md).
- **Archetypes D or E** (Long-Horizon Research/ML/AI4Science, Multi-Agent/Harness R&D) → read [`references/research-and-harness.md`](references/research-and-harness.md).
- **Auditing, cutting a bloated `/init` draft, pruning stale rules, or configuring cross-tool shims** → read [`references/audit-and-pruning.md`](references/audit-and-pruning.md).

**Done when**: the matching template or audit rubric is in context and unneeded references stay unread.

### Step 4: Draft or refactor under hard invariants

Apply all eight invariants while writing (write in the repository's primary working language):

1. **Commands first, exact flags included**: Provide copy-pasteable, non-interactive commands (e.g., `pnpm --filter web test -- --run`, `uv run pytest tests/unit -q`). Avoid generic "run tests".
2. **Sharp context pointers**: Every pointer to `docs/` or `STATE.md` must state *what* the target holds and *which branch/action* triggers reading it (e.g., *"Before editing database schemas or migrations, read `docs/db-migrations.md`"*).
3. **Environment as source of truth**: Omit directory listings, manifest scripts, or language basics the agent can read in one lookup. Record only what the environment does not confess: non-default package managers, version-specific pitfalls, architectural boundaries, and verified gotchas.
4. **Failure-driven rules only**: Every constraint must trace to a real failure mode or an error an agent would predictably make without it. Cut aspirational platitudes (*"write clean, maintainable code"*, *"think carefully"*) completely.
5. **Positive framing + three-tier boundaries**: State desired behavior positively so forbidden patterns are not primed into attention. Use **Always / Ask First / Never** only for genuine boundaries, pairing each `Never` with the approved alternative.
6. **Zero dynamic directions or process traces**: Never hardcode transient exploration directions, hypotheses, or "current phase" traces into `AGENTS.md`. Keep mutable state in `STATE.md` (pointed to by an ordered *Read First* section) so direction changes never become stale context pollution.
7. **Single responsibility for meta-agent repos**: Never share one `AGENTS.md` between **designing/iterating an agent harness** and **executing that harness on benchmarks**. Isolate them into separate repos or sandboxes with distinct `AGENTS.md` files, and scope verification commands by agent role.
8. **Concise behavioral guardrails**: When useful for engineering repos, prefer compact behavioral contracts (clarify ambiguity before bulk edits, minimal direct implementation, surgical diffs restricted to task scope, verified completion criteria) over verbose prose.

### Step 5: Verify and prune before finishing

Before concluding, verify every item on this checklist:
- [ ] Every CLI command in `AGENTS.md` matches an actual script/tool in the repo and exits cleanly without hanging in watch mode.
- [ ] Every referenced file path exists on disk (or was created in the same change).
- [ ] Root `AGENTS.md` is **≤ 150 lines** (**≤ 100 lines** for monorepos), with zero lint-redundant style prose and zero no-op sentences.
- [ ] No dynamic research direction, transient TODO, or session trace is hardcoded into `AGENTS.md`.
- [ ] If `CLAUDE.md` is present, it bridges via `@AGENTS.md` (or symlink) rather than duplicating content.
- [ ] Every hard zero-exception rule has been flagged for mechanical enforcement (Hook / CI / Linter) instead of relying solely on text.
