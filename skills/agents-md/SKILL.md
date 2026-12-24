---
name: agents-md
description: Author, audit, refactor, or prune AGENTS.md and CLAUDE.md. Design or audit agent workspace folders and file discovery for engineering, Auto Research, and mixed repos. Use for noisy searches, cross-session handoffs, scoped rules, or isolating harness design from benchmark execution.
---

# Agent instructions and workspace design

## Pick the task first

- **Folder design, noisy retrieval, mixed engineering/research work, or lost handoffs** — use [Workspace design](references/workspace-design.md). Trace a task from its entry point to the evidence or verification command. For a layout-only request, report or implement the requested scope and stop after those checks. Do not generate instruction files by default.
- **Instruction authoring or maintenance** — follow the workflow below. When both tasks apply, bring only the verified entry points and non-obvious boundaries from the layout review into the instructions.

**Done when** the requested deliverable and the permitted read/write scope are clear.

Keep durable navigation and recurring pitfalls in project guidance. Keep mutable state and evidence in the files or systems that own them.

- **Attention budget**: Keep the root focused on rules that change behavior across tasks. Use representative tasks to decide what to prune.
- **Empirical baseline**: In [two repair benchmarks, §4.2](https://arxiv.org/html/2602.11988v3), model-generated guidance raised mean inference cost by 20% and 23% without significant resolution gains. A [different PR replay study](https://arxiv.org/html/2601.20404v2) found lower median runtime with selected project instructions but did not fully evaluate functional correctness. Test both cost and outcomes on representative tasks.
- **Single source of truth**: Maintain `AGENTS.md` as the cross-tool canonical file. When using Claude Code, keep a minimal `CLAUDE.md` containing `@AGENTS.md` (plus any Claude-only overrides) **next to every `AGENTS.md`, nested ones included**, and put personal overrides in gitignored `CLAUDE.local.md`. Tools discover these files differently; before relying on nested files or a tool other than Codex, check the loading table in [`references/audit-and-pruning.md`](references/audit-and-pruning.md#4-cross-tool-loading-behavior).

## Workflow

### Step 1: Inspect the environment and classify the repo

Inspect the repository before writing a word:
- Build, test, lint, and package manifests (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, CI workflows).
- Launch directory, active source and test roots, generated outputs, ignore rules, and any existing `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.cursor/`, or `docs/` files.

Select the primary archetype and any additional workflow affected by the request.
- **A. App / Fullstack** (single product web, backend, or mobile codebase)
- **B. Monorepo** (multiple packages, services, or tech stacks)
- **C. Library / SDK / CLI** (published contract with external consumers)
- **D. Long-Horizon Research / ML / AI4Science** (multi-session exploration, experiments, literature, remote compute)
- **E. Multi-Agent / Harness R&D** (building and benchmarking an agent framework itself)

**Done when** you can name the applicable workflows, launch directories and available checks. Report missing tools or untested commands explicitly.

### Step 2: Route every candidate rule to the right layer

Do not dump everything into root `AGENTS.md`. Place each rule at the narrowest layer that enforces it:

| Rule / Knowledge Type | Destination | Why |
| --- | --- | --- |
| Zero-exception guardrail (no force-push, no `.env` reads, mandatory typecheck gate) | **Hooks / `permissions.deny` / CI** | `AGENTS.md` is advisory; hard boundaries must fail mechanically |
| Code formatting, import sorting, style lints | **Linter / Formatter config** | LLMs mimic nearby code; deterministic tools enforce style at zero token cost |
| Multi-step repeatable workflow (release, migration, audit) | **`SKILL.md` / slash command** | Load procedural steps only when invoked |
| Directory- or file-type-specific conventions | **Nested `AGENTS.md` (+ `CLAUDE.md` shim) or `.claude/rules/`** | Avoid polluting unrelated tasks with local rules |
| Per-run settings, outputs, negative results and review decisions | **Existing tracker or versioned run records** | An experiment must remain interpretable after defaults change |
| Dynamic directions, current progress, open questions | **`STATE.md` (or the repo's existing equivalent) + descriptive git commits** | Stale status misleads worse than missing status |
| Deep specs, runbooks | **`docs/*.md` behind a pointer** | Keep root legible |
| Project facts sitting in one agent's private memory | **The repo files above**; keep only personal preferences in memory | Other tools, teammates, and sessions started elsewhere cannot see private memory |
| Always-needed map, exact commands, repo-wide gotchas & invariants | **Root `AGENTS.md`** | High-signal passive context needed on every turn |

**Done when** every rule has an authoritative home and any other references point to it.

### Step 3: Load the relevant references

Load the relevant sections for each affected workflow. In mixed repos, distinguish the application change from the experimental comparison.
- **Archetypes A, B, or C** (App/Fullstack, Monorepo, Library/SDK/CLI) → read [`references/engineering-templates.md`](references/engineering-templates.md).
- **Archetypes D or E** (Long-Horizon Research/ML/AI4Science, Multi-Agent/Harness R&D) → read [`references/research-and-harness.md`](references/research-and-harness.md).
- **Search scope, feature-to-test routing, run evidence or handoff design** → use [Workspace design](references/workspace-design.md) for the matching task.
- **Auditing, cutting a bloated `/init` draft, pruning stale rules, or configuring cross-tool shims** → read [`references/audit-and-pruning.md`](references/audit-and-pruning.md).

**Done when** the relevant template or audit rubric is in context and unrelated references stay unread.

### Step 4: Draft or refactor

Write in the repository’s primary working language. Apply the relevant guidance below.

1. **Commands first, exact flags included**: Provide copy-pasteable, non-interactive commands (e.g., `pnpm --filter web test -- --run`, `uv run pytest tests/unit -q`). Avoid generic "run tests".
2. **Sharp context pointers**: Every pointer to `docs/` or `STATE.md` must state *what* the target holds and *which branch/action* triggers reading it (e.g., *"Before editing database schemas or migrations, read `docs/db-migrations.md`"*).
3. **Environment as source of truth**: Omit directory listings, manifest scripts, or language basics the agent can read in one lookup. Record only what the environment does not confess: non-default package managers, version-specific pitfalls, architectural boundaries, and verified gotchas.
4. **Failure-driven rules only**: Every constraint must trace to a real failure mode or an error an agent would predictably make without it. Cut aspirational platitudes (*"write clean, maintainable code"*, *"think carefully"*) completely.
5. **Positive framing + three-tier boundaries**: State desired behavior positively so forbidden patterns are not primed into attention. Use **Always / Ask First / Never** only for genuine boundaries, pairing each `Never` with the approved alternative.
6. **Zero dynamic directions or process traces**: Never hardcode transient exploration directions, hypotheses, or "current phase" traces into `AGENTS.md`. Avoid volatile facts too (test counts, "latest result"). Keep mutable state in `STATE.md`, or in a results index or open-questions file the repo already maintains, and point to it from an ordered *Read First* section. Use Git history to recover relevant revisions when available.
7. **Single responsibility for meta-agent repos**: Never share one `AGENTS.md` between **designing/iterating an agent harness** and **executing that harness on benchmarks**. Isolate them into separate repos or sandboxes with distinct `AGENTS.md` files, and scope verification commands by agent role. Keep instruction files out of any directory above the sandbox that the runtime reads. Check the actual launch directory and loaded rules.
8. **Concise behavioral guardrails**: When useful for engineering repos, prefer compact behavioral contracts (clarify ambiguity before bulk edits, minimal direct implementation, surgical diffs restricted to task scope, verified completion criteria) over verbose prose.

**Done when** each retained instruction has a known purpose, a scope and a verification path. Examples and proposed commands are labeled separately from observed behavior.

### Step 5: Verify and prune before finishing

Before concluding, verify every item on this checklist:
- [ ] Check command names, working directories, flags and non-interactive behavior. Run safe, in-scope checks. Inspect costly or externally mutating commands without executing them solely to verify documentation.
- [ ] Every referenced file path exists on disk (or was created in the same change).
- [ ] Root guidance omits lint-redundant style prose and no-op sentences. A reader can find the relevant instructions without loading unrelated workflows.
- [ ] For workspace changes, demonstrate the route from a real task to its target and check, including recovery of intentionally excluded evidence.
- [ ] No dynamic research direction, transient TODO, or session trace is hardcoded into `AGENTS.md`.
- [ ] For Claude Code projects, verify the configured instruction loading. Where the project uses shims, each `CLAUDE.md` bridges via `@AGENTS.md` (or symlink) rather than duplicating content, and every nested `AGENTS.md` has its own `CLAUDE.md` shim.
- [ ] For Codex, check active instructions against the configured [project instruction limit](https://developers.openai.com/codex/guides/agents-md/) for the intended launch paths (32 KiB combined by default).
- [ ] Every hard zero-exception rule has been flagged for mechanical enforcement (Hook / CI / Linter) instead of relying solely on text.
