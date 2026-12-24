# Workspace design for engineering and Auto Research

Use this branch for folder design, search noise, unreliable handoffs, or a project that both ships software and runs experiments. For a layout-only request, finish with the checks below. For an instruction edit, carry only verified, non-obvious routes into the project's guidance.

## 1. Trace real tasks before proposing folders

Pick a representative request per active workflow. Record the launch directory, the actual tool and arguments, the first useful match, the intended write target, and the check that decides success. For a new project, label these as proposed routes.

| Task | First read | Write target | Acceptance check |
| --- | --- | --- | --- |
| Fix an application setting | Active config loader, caller, failing fixture | Service and regression test | The setting reaches the real entry point and changes behavior |
| Compare that setting with a baseline | Protocol, baseline ID, frozen evaluation inputs | Fresh run directory and later a decision | Comparable inputs, coverage and per-item differences verified |
| Resume interrupted work | Current state plus live records | None during inspection | Identify what finished, what is missing and what can wait |

Prefer a small change to search scope, an entry point or an index when it fixes the problem. Preserve package boundaries, imports, data paths and build conventions. An audit does not imply permission to move files, delete old versions, change ignore rules or submit jobs.

**Done when** each observed failure has a concrete path or tool call and a proposed way to retest it. If existing routes work, keep them.

## 2. Choose the unit that stays together

The following paths are examples. Adapt names to the host repo. Run commands from the stated directory only after checking that the paths and tools exist.

### Engineering / Vibe Coding

- Group by the change the agent must land. Pair implementation and tests by proximity or predictable paths such as `src/search/` and `tests/search/`. Keep independent deployment boundaries. Give cross-package interfaces a contract test and name the affected callers.
- Trace the live entry point through defaults, overrides and callers. Identify generated code and its source. Use Git to recover obsolete versions where possible. If several versions are live, record the routing condition and tests for each.
- Keep the smallest input that reproduces the bug with the regression test. Retain diagnostic screenshots only when they are required evidence. Isolate concurrent worktrees, ports, logs and test databases when they would collide.
- Verify in layers. Exercise the smallest failing case, check the real config path, then cover affected callers or end-to-end behavior. Inspect the diff for unrelated edits. A successful unit test alone cannot establish that the service used a setting.

**Worked check.** If a ranker scores `w * title + (1 - w) * body`, two documents with scores A=(1, 0.2), B=(0, 0.7) should reverse order between w=0.2 and w=0.4. If the direct test passes and the service test fails, inspect parameter propagation before changing the formula. This fixture cannot establish search quality.

**Done when** a fresh session can locate the active implementation, smallest reproducer and targeted check. Report the checks run and any unverified dependencies.

### Auto Research

- Group by a comparison that someone can audit later. Reuse the existing tracker or assign a fresh, collision-safe run ID before launching. Record the question, parent or baseline ID, intended change, primary metric and denominator, budget and stop condition.
- Preserve the effective settings after overrides, retrievable code revision and local patch, environment, dataset and split IDs, evaluator version, seeds where relevant, and artifact locations. A digest can detect drift but cannot recover the original. Keep secrets out of snapshots.
- Keep small records together, for example `runs/<id>/{protocol.md,plan.md,resolved.toml,result.md}`. Link to durable per-item predictions, logs and checkpoints by ID. Rebuild secondary indexes by dataset, model or seed from the records. Avoid copying the entire source tree per run.
- Distinguish planned, submitted, finished, failed and reviewed work. Capture external job IDs and read-only status commands. A plan alone does not prove a job started. Check the scheduler before resubmitting. Preserve failed attempts and completed negative results separately.
- Compare item IDs, splits, missing rows, timeouts, units and denominators before ranking. If conditions differ, record the discrepancy. Promote a candidate only under the agreed criterion. Keep final held-out evaluation separate from tuning.
- For literature reviews, use a source ID, edition, URL and page/figure/table locator. Link claims, caveats and counterexamples from topic notes. Label unverified claims.

**Worked check.** A baseline hits 80/100 queries and a candidate reports 78/95. Check the missing five IDs. If all five timed out and the protocol counts them as misses, the candidate scored 78/100. If the cause is unknown, leave the comparison unresolved.

**Done when** a reviewer can find the actual inputs, raw evidence, evaluation rule and decision for one run without relying on chat history. State what cannot be verified.

### Mixed repository

Share the implementation when both tasks require the same code. Keep application defaults, experiment overrides, evaluation and run outputs separately addressable. An illustrative split is:

```text
app/
  configs/search.toml        active application defaults
  src/search/rank.py         shared implementation
  tests/search/              fixture and service regression
research/
  eval/                      versioned scorer and input manifest
  runs/<id>/                 protocol, effective values and evidence links
  decisions/<id>.md          adoption, rejection or open question
```

Pass experimental parameters explicitly. After review, change the product default in a separate engineering change, link the decision and add regression coverage. Use the stricter sandbox policy for independent benchmark agents or hidden evaluation material.

**Done when** a trial can write new results without changing the application default or an older run, and a product change can be tested without scanning experiments.

## 3. Test the view the agent actually receives

Start with the real working directory and the agent's search tool. For example, from a mixed repo root with the layout above, choose a term known to occur in both source and experiment records:

```sh
rg -l 'title_weight' app/src/search/ app/configs/ app/tests/search/
rg -l 'title_weight' research/runs/h01-r017/resolved.toml
```

Compare ordinary discovery, the scoped query and the explicit historical lookup. Keep a known relevant file as a positive control. If an expected match disappears, check aliases, callers, generated files, ignored paths and different launch directories. Widen deliberately. Do not print raw logs or secrets just to count matches.

- [Git ignore rules](https://git-scm.com/docs/gitignore) affect untracked files. Tracked run summaries can remain versioned.
- [ripgrep filtering](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md) can exclude run outputs from routine searches via `.ignore` or `.rgignore`. Test explicit lookup and other indexers separately. Check the impact on teammates before editing shared patterns.
- File permissions, mounts and execution environments govern access. Ignore patterns and Markdown instructions do not enforce evaluator isolation.

**Done when** a before/after check shows which useful paths survived, which irrelevant paths dropped out, and how to recover excluded evidence. Count returned paths or bytes as tool observations only. Measure agent cost and correctness separately.

## 4. Test a fresh handoff

Keep project instructions stable. Put changing judgments in one existing state file or tracker. Store evidence with its producing run and link by stable ID. With parallel writers, give one owner responsibility for merging current state.

- **Engineering** — from the intended worktree, inspect branch, staged, unstaged and untracked changes. Locate the failing check and reproduction command before editing.
- **Research** — reconcile the last reviewed baseline and remaining budget with newer run records and scheduler state. Test a result that arrived after the last handoff. The next session should flag it for review without launching it again.

**Done when** a fresh reader can report the evidence paths, allowed next action and stop condition. For an audit, return the smallest proposed change plus verification gaps. For requested implementation, update callers, documentation and tests that depend on moved paths.

## Report the audit

For each task, return the launch directory, observed tool and scope, expected versus actual matches, allowed writes, proposed change, and verification result. Flag unknowns and tests you did not run. An illustrative finding:

> From the repo root, the app search also returned prior experiments. Limiting it to source, config and tests retained the active loader and fixture. The baseline is still reachable by explicit ID. Keep the tree. Use the narrower search for app changes.

## Evidence and limits

- [Worked tutorial and reproducible search probe](https://blog.oppenheimer123.xyz/blog/codex-research-workspace/). In a synthetic workspace, sorting 62 matching files into folders still gave 62 hits. Scoping the command to source returned two. The measurement describes search output only.
- [Anthropic on context retrieval](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) and [OpenAI on per-worktree verification](https://openai.com/index/harness-engineering/) describe engineering practices. Test them against the target workflow.
- [FS-Researcher, §4.2](https://arxiv.org/html/2602.01566v2) changed the control files and note organization together. Its ablation cannot determine an optimal directory depth.
