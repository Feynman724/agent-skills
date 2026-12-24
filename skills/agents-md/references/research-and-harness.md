# Research & Multi-Agent Harness Templates (Archetypes D, E)

Use these templates for long-horizon scientific/ML exploration and for repositories that design and benchmark multi-agent harnesses.

---

## Archetype D: Long-Horizon Research / ML / AI4Science

**Core failure modes to prevent**:
1. Hardcoding transient research hypotheses or "current phase" traces into `AGENTS.md` — once the direction pivots, those lines silently poison every future session.
2. Context amnesia across dozens of sessions — rediscovering dead ends or silently overwriting historical notes.
3. Reasoning shortcuts — mistaking in-sample fit for generalization, fabricating or citing unread numbers, leaking test sets, or saturating a local laptop with heavy compute.

**Design rule**: `AGENTS.md` holds only the **stable meta-map, read-on-start pointer chain, epistemic rigor rules, and compute boundaries**. Use the existing tracker or a short state file for current priorities. Preserve the protocol and evidence used by each run separately.

**Run evidence and resumption**: use the [research and handoff checks](workspace-design.md) when defining the workspace. Adapt names to the repo.
- Keep the current question, comparison criteria and budget in the active protocol. Save its version with each run, together with the effective configuration, code/data revisions, evaluation procedure and evidence locations.
- Keep a new ID per attempt. Distinguish an execution failure from a completed negative result. Compare coverage and denominators before promoting a baseline.
- Reconcile the last reviewed state with new outputs and external job status before submitting more work. Inspection alone never starts a job.
- For literature tasks, preserve the original locator and link claims to sources, including contradictory evidence and limits.

**Done when** another session can trace a decision to its inputs and identify late results without resubmitting work. An ordinary product plus experiment repo can share source. Apply Archetype E when the task itself requires independent benchmark execution.

**State handoff between sessions**:
- If the repo already keeps a results index or an open-questions file, use those instead of adding `STATE.md`; two state files drift apart.
- Commit with descriptive messages. Git history plus a short progress file is what lets a fresh session catch up ([Anthropic, long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)).
- For checklists that agents tick off, prefer JSON with a status field: the same post found models less likely to rewrite JSON than Markdown.
- Update the state file in the same change that makes it outdated.

```markdown
# AGENTS.md — Project Entry Map

Goal: <One sentence stating the ultimate research objective and fixed premise; no dynamic directions here.>

## Read First (Research Sessions)
0. Read `STATE.md` and the current protocol it names. Cross-check baseline and pending runs with their records and job status. Use Git history to locate code changes.
1. `docs/index.md`: one line per research note with conclusion, evidence grade, and supersession status.
2. `docs/open_questions.md`: exact current gaps and pending experiments.
3. Before launching remote compute jobs, read `docs/compute-guide.md`.

## Directory Map
| Path | Role | Maintenance Rule |
| --- | --- | --- |
| `docs/` | Durable notes, literature verification, dead-end postmortems | Treat published notes as append-only; log corrections in a new entry and annotate `docs/index.md` |
| `src/` | Reusable models, loaders, metrics, solvers | Never import from `experiments/` into `src/` |
| `experiments/` | Run scripts and configs | Preserve referenced paths or update all consumers during a migration |
| `runs/<id>/` | Protocol snapshot, effective parameters and results | Keep prior evidence addressable, including failed runs. Link large artifacts by durable location |
| `sealed/` | Pre-registered predictions frozen before evaluation | Never inspect held-out test data until predictions are committed in `sealed/` |

## Research & Execution Discipline
1. **Files are memory**: persist each completed milestone to disk before starting the next; for long outputs, create the file first and append incrementally.
2. **Generate before pruning**: enumerate plausible mechanisms and routes before narrowing; document the exact failure cause before abandoning any route.
3. **Grade every claim**:
   - `[A]` Verified from primary source or executed run (include page/figure or log path)
   - `[B]` Strictly derived
   - `[C]` Evidence-backed inference
   - `[D]` Conjecture (unverified)
   - Never fabricate numbers; mark any citation not read from the primary paper as `unverified`.
4. **Guard against reasoning shortcuts** (append newly observed traps here and periodically condense):
   - Good fit on seen data does not validate generalization; only unseen data tests a prediction.
   - Verify identical quantity, definition, units, and protocol before comparing two numbers.
   - Investigate implementation bugs (units, convergence, seeds, data leakage) before attributing anomalies to theory.
5. **Reproducibility & compute boundaries**:
   - Pass explicit `seed` values into all stochastic code; resolve data via env vars/configs, never hardcoded local paths or `cuda:0`.
   - Keep datasets and model checkpoints (`.pt`, `.ckpt`, `.safetensors`) out of Git.
   - Use the project’s approved compute environment and budget. For authorized remote runs, record job IDs, output locations and read-only status commands immediately.

## Standing User Rulings (Prune When Superseded)
- <Keep only currently active hard rulings; delete superseded rulings instead of stacking overrides.>
```

---

## Archetype E: Multi-Agent / Harness R&D & Benchmarking

**Critical failure mode**: putting **harness design/research** and **harness execution on benchmarks** in the same directory and `AGENTS.md`. When both share one file:
- Execution subagents ingest meta-research notes and leak design discussions into benchmark runs.
- One `AGENTS.md` tries to serve conflicting roles (evolving the harness vs. being the harness).
- Unscoped rules like *"run the full test suite before finishing"* make every planner/coder/reviewer subagent loop waste huge context and time.

**Mandatory architecture: Dual-Repo / Dual-Sandbox Isolation**
- **Repo 1 (Meta / Design Repo)**: owns harness source code, unit tests, trace analysis, and architecture iterations.
- **Repo 2 (Execution / Benchmark Sandbox)**: isolated directory containing only the exported thin harness, the benchmark task, and raw trace outputs. Use a sibling of Repo 1, never a subdirectory of it.

**Instruction-file leakage checks** (run before the first benchmark):
- Agents load instruction files from parent directories. Confirm no `AGENTS.md`, `CLAUDE.md`, or `GEMINI.md` sits in any directory above the sandbox, including the folder that holds both repos.
- User-level files (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.gemini/GEMINI.md`) also reach benchmark agents unless the launch flags exclude them.
- Name benchmark prompts `task.md` or `description.md` in Repo 1, so the design agent does not load them as its own instructions.

### Repo 1 Template: Harness Design & Analysis Repo (`<project>/AGENTS.md`)

```markdown
# AGENTS.md — Harness R&D Repository

## Scope (Single Responsibility)
This repository designs, implements, unit-tests, and iterates the multi-agent harness, and analyzes execution traces.
Execute all benchmark runs strictly inside an external isolated sandbox directory; keep benchmark workspaces out of this repo root.

## Design Invariants
- **Thin harness**: leverage native capabilities of the underlying agent runtime (e.g., Claude Code / Codex) without stacking redundant orchestration layers.
- **Trace-first observability**: every trial run emits structured event traces and metric breakdowns suitable for direct human inspection.
- **Unit tests**: `uv run pytest tests/ -q`

## Iteration Loop
1. Export the current harness into an isolated sandbox and run **1 representative benchmark task** first.
2. Inspect the full raw trace (human + agent) to identify structural bottlenecks (coordination overhead, premature convergence, duplicate work, eval bottlenecks).
3. Refactor the harness cleanly in this repo and cover changes with unit tests rather than bolting on prompt patches.
4. Expand to broader benchmark suites only after single-task traces are clean.
```

### Repo 2 Template: Execution Sandbox (`<sandbox>/AGENTS.md`)

```markdown
# AGENTS.md — Multi-Agent Execution Protocol

## Scope
You are operating inside an isolated benchmark execution sandbox. Focus exclusively on solving the task under `task/`.

## Role-Scoped Rules
- Act strictly within your assigned role (`planner`, `worker`, `verifier`).
- Run expensive full-suite evaluations only when acting as `verifier` (or when explicitly instructed); `worker` agents run targeted local checks only.

## Thin Coordination Protocol
- **Read**: inspect `workspace/shared_board.md` for prior attempts and current best scores before proposing changes.
- **Write**: place changes in your assigned branch/worktree and log hypothesis, diff summary, and local check output to `workspace/runs/<run_id>.json`.
- **Stop condition**: stop and report once `task/verify.sh` exits `0` or your turn budget expires.
```
