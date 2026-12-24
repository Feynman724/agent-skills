# agent-skills

A curated collection of reusable Agent Skills for Claude Code, Codex, Cursor, Antigravity, Gemini CLI, and other agents supporting the open [Agent Skills](https://skills.sh/) standard.

## Install

Install all skills in this repository with the Skills CLI:

```bash
npx skills add Feynman724/agent-skills
```

Or install a specific skill globally:

```bash
npx skills add Feynman724/agent-skills --skill agents-md -g
```

## Available Skills

| Skill | Path | Description |
| --- | --- | --- |
| **`agents-md`** | [`skills/agents-md/SKILL.md`](skills/agents-md/SKILL.md) | Write and audit `AGENTS.md` and `CLAUDE.md`. Design or review agent workspaces for apps, monorepos, libraries, Auto Research and multi-agent harnesses. |

## Workspace design with `agents-md`

Use the [workspace guide](skills/agents-md/references/workspace-design.md) to trace a task from its first search to the evidence that verifies it. The named paths are examples. Keep a working layout when a narrower query or a better pointer solves the problem.

| Request | What the skill checks |
| --- | --- |
| Engineering / Vibe Coding | Active implementation, minimal fixture, test command and affected callers |
| Auto Research | Baseline, effective configuration, comparable inputs, missing outcomes and review state |
| Both in one repository | Shared source, isolated experiment writes and an explicit path to adopting a result |

Example requests in a client that supports explicit skill mentions:

```text
$agents-md Audit this workspace read-only. Trace a search ranking bug to its test.
Show which paths to read, edit or skip, and where the search has to widen.

$agents-md Review the experiment handoff without starting any jobs.
Which newer outcomes need review? Can we recover the baseline and denominator?
```

[Worked tutorial with interactive examples (中文 / English)](https://blog.oppenheimer123.xyz/blog/codex-research-workspace/)

## Evidence behind the recommendations

- [Evaluating AGENTS.md, §4.2](https://arxiv.org/html/2602.11988v3) found no significant resolution gain from generated context files on two repair benchmarks. Their mean inference costs rose 20% and 23%. [A PR replay study](https://arxiv.org/html/2601.20404v2) measured lower median runtime on selected repositories but did not comprehensively evaluate correctness. Evaluate both outcomes on your own tasks.
- [OpenAI harness engineering](https://openai.com/index/harness-engineering/) describes a short project entry point, deeper conditional docs, and separate application instances per worktree.
- [Vercel’s Next.js evaluation](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) found that a compact local documentation index helped on its framework tasks. Keep pointers specific to a verified need.
- [Anthropic’s long-running agent harness](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) uses a progress file and Git history to resume work across context windows.

## Applying these practices

- Check the [cross-tool loading guide](skills/agents-md/references/audit-and-pruning.md#4-cross-tool-loading-behavior) before depending on nested instructions. Enforce hard boundaries with the relevant runtime permissions, hooks or CI checks.
- For projects that design and benchmark an agent harness, [isolate benchmark execution](skills/agents-md/references/research-and-harness.md) from design notes. An ordinary product with experiments can share code and separate outputs.

Practitioner influences include the GitHub Blog, HumanLayer, Boris Cherny, Andrej Karpathy and Mitchell Hashimoto. Treat these patterns as starting points to verify on your own tasks.

## Repository Layout

```text
agent-skills/
├── AGENTS.md                        # Dogfooded repo instructions
├── CLAUDE.md                        # Cross-tool @AGENTS.md shim
├── README.md
└── skills/
    └── agents-md/
        ├── SKILL.md                 # Task routing and verification (<150 lines)
        └── references/
            ├── engineering-templates.md
            ├── research-and-harness.md
            ├── workspace-design.md
            └── audit-and-pruning.md
```

## License

MIT
