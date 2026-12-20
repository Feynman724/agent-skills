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
| **`agents-md`** | [`skills/agents-md/SKILL.md`](skills/agents-md/SKILL.md) | Author, audit, refactor, and prune `AGENTS.md` / `CLAUDE.md` files across 5 project archetypes (App/Fullstack, Monorepo, Library/SDK/CLI, Long-Horizon Research/AI4Science, and Dual-Repo Multi-Agent Harnesses). |

## Design Principles Behind `agents-md`

Synthesized from empirical research and production engineering playbooks:

- **ETH Zurich SRI Lab** ([*Evaluating AGENTS.md*](https://arxiv.org/abs/2602.11988)) — context files did not generally improve success rates and added 20%+ inference cost; repository overviews did not help. Write only what the agent needs and cannot find itself.
- **OpenAI Harness Engineering** — give the agent a ~100-line map, not a 1,000-page manual.
- **Vercel Agent Evals** — passive compressed doc indexes in `AGENTS.md` outperform unprompted on-demand skill lookups.
- **Anthropic Claude Code Guidelines** — `AGENTS.md`/`CLAUDE.md` is advisory context; enforce zero-exception rules via Hooks/CI/Linters and scope local rules via nested files or `.claude/rules/`.
- **Anthropic long-running agent harness** ([post](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)) — session state lives in a progress file plus git history, not in the instruction file.
- **Vendor loading rules** (Claude Code, Codex, Gemini CLI docs) — which files each tool really loads, and the setups where a nested `AGENTS.md` is silently ignored.
- **GitHub & X Practitioner Consensus** (GitHub Blog 2,500+ repo analysis, HumanLayer, Boris Cherny, Andrej Karpathy, Mitchell Hashimoto) + **long-horizon research / multi-agent harness separation** (never hardcode dynamic directions or traces; isolate harness-design and benchmark-execution sandboxes).

## Repository Layout

```text
agent-skills/
├── AGENTS.md                        # Dogfooded repo instructions
├── CLAUDE.md                        # Cross-tool @AGENTS.md shim
├── README.md
└── skills/
    └── agents-md/
        ├── SKILL.md                 # Core workflow & hard invariants (<150 lines)
        └── references/
            ├── engineering-templates.md
            ├── research-and-harness.md
            └── audit-and-pruning.md
```

## License

MIT
