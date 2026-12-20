---
name: agents-md
description: Author, audit, refactor, or prune AGENTS.md and CLAUDE.md files across software, monorepo, library/CLI, scientific research, and multi-agent harness repos. Use when bootstrapping a repo's agent instructions, tightening a bloated CLAUDE.md/AGENTS.md, routing rules across hooks/skills/docs, or isolating harness-design and execution sandboxes.
---

# AGENTS.md Authoring & Maintenance

Treat `AGENTS.md` as a **navigation map and failure log**, never a 1,000-page manual.

- **Attention budget**: Frontier models reliably track ~150–200 instructions total, and the host harness spends ~50 before your file loads. Target **60–150 lines** for a root `AGENTS.md` (**≤ 100 lines** in a monorepo).
- **Empirical baseline**: On bug-fix benchmarks, context files (generated or human-written) did not generally improve success rates and added 20%+ inference cost; agents followed the instructions well, but repository overviews did not help ([arXiv 2602.11988](https://arxiv.org/abs/2602.11988)). So include only what the agent needs and cannot find in the repo or README. Natural-language rules remain advisory and never replace mechanical enforcement.
- **Single source of truth**: Maintain `AGENTS.md` as the cross-tool canonical file. When using Claude Code, keep a minimal `CLAUDE.md` containing `@AGENTS.md` (plus any Claude-only overrides) **next to every `AGENTS.md`, nested ones included**, and put personal overrides in gitignored `CLAUDE.local.md`. Tools discover these files differently; before relying on nested files or a tool other than Codex, check the loading table in [`references/audit-and-pruning.md`](references/audit-and-pruning.md#4-cross-tool-loading-behavior).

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
| Directory- or file-type-specific conventions | **Nested `AGENTS.md` (+ `CLAUDE.md` shim) or `.claude/rules/`** | Avoid polluting unrelated tasks with local rules |
| Dynamic directions, current progress, open questions | **`STATE.md` (or the repo's existing equivalent) + descriptive git commits** | Stale status misleads worse than missing status |
| Deep specs, runbooks | **`docs/*.md` behind a pointer** | Keep root legible |
| Project facts sitting in one agent's private memory | **The repo files above**; keep only personal preferences in memory | Other tools, teammates, and sessions started elsewhere cannot see private memory |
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
6. **Zero dynamic directions or process traces**: Never hardcode transient exploration directions, hypotheses, or "current phase" traces into `AGENTS.md`. Avoid volatile facts too (test counts, "latest result"). Keep mutable state in `STATE.md`, or in a results index or open-questions file the repo already maintains, and point to it and to `git log --oneline -20` from an ordered *Read First* section.
7. **Single responsibility for meta-agent repos**: Never share one `AGENTS.md` between **designing/iterating an agent harness** and **executing that harness on benchmarks**. Isolate them into separate repos or sandboxes with distinct `AGENTS.md` files, and scope verification commands by agent role. Keep instruction files out of any directory above the sandbox: agents load them from parent directories.
8. **Concise behavioral guardrails**: When useful for engineering repos, prefer compact behavioral contracts (clarify ambiguity before bulk edits, minimal direct implementation, surgical diffs restricted to task scope, verified completion criteria) over verbose prose.

### Step 5: Verify and prune before finishing

Before concluding, verify every item on this checklist:
- [ ] Every CLI command in `AGENTS.md` matches an actual script/tool in the repo and exits cleanly without hanging in watch mode.
- [ ] Every referenced file path exists on disk (or was created in the same change).
- [ ] Root `AGENTS.md` is **≤ 150 lines** (**≤ 100 lines** for monorepos), with zero lint-redundant style prose and zero no-op sentences.
- [ ] No dynamic research direction, transient TODO, or session trace is hardcoded into `AGENTS.md`.
- [ ] If `CLAUDE.md` is present, it bridges via `@AGENTS.md` (or symlink) rather than duplicating content, and every nested `AGENTS.md` has its own `CLAUDE.md` shim.
- [ ] The combined size of all `AGENTS.md` files from the repo root down to any working directory stays under 32 KiB (Codex's default cap).
- [ ] Every hard zero-exception rule has been flagged for mechanical enforcement (Hook / CI / Linter) instead of relying solely on text.
