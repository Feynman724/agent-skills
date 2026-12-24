# Engineering Templates (Archetypes A, B, C)

Adapt the matching template to the repository's primary language and verified tooling. Strip any section that adds no non-inferable information.

## Routing a change to its verification

For agent workspace design or noisy searches, follow the [engineering and retrieval checks](workspace-design.md). Derive a short rule only if it resolves an observed ambiguity:

- Trace one request through the effective config, caller, implementation, minimal fixture and test. Pair by feature or mirrored source/test paths where the existing build permits it.
- Identify generated files and their source. Give the local test command and the condition that widens the check to other packages or end-to-end behavior.
- In a mixed product/research repo, a trial writes its effective settings and results under a new run ID. A reviewed decision can lead to a separate application change with a regression test.

**Done when** an agent can find the live entry point, identify the permitted write targets and name the verification command from the intended launch directory. Confirm the examples below against the project before adopting them.

---

## Archetype A: Web / Backend / Fullstack Application

**Priorities**: exact stack versions, exact non-interactive verification commands, layer boundaries, schema/migration safety, surgical-change discipline.
**Exclude**: formatting or lint rules already enforced by Prettier/ESLint/Ruff/gofmt.

```markdown
# AGENTS.md

## Stack
- Backend: FastAPI (Python 3.12) + SQLAlchemy 2.0 + PostgreSQL; manage packages strictly with `uv`.
- Frontend: Next.js 16 (App Router) + TypeScript strict + Tailwind v4; manage packages strictly with `pnpm`.

## Commands (Run matching checks before finishing)
- Backend unit tests: `uv run pytest tests/unit -q` (single file: `uv run pytest path/to/test.py`)
- Backend lint & types: `uv run ruff check . && uv run mypy src/`
- Frontend types & tests: `pnpm --filter web typecheck && pnpm --filter web test -- --run`

## Architecture Map & Conditional Reads
- `backend/src/domain/`: pure business logic (keep free of HTTP and ORM imports).
- `backend/src/api/`: route handlers only (validate input, delegate to `domain/`).
- Before modifying database models or writing migrations, read `docs/db-migrations.md`.
- Before adding or changing third-party API integrations, read `docs/external-apis.md`.

## Working Contract
- Surface ambiguity when it affects the public contract, write scope or verification plan.
- Implement the simplest direct solution; avoid speculative abstractions.
- Keep diffs surgical: modify only files directly required by the task; leave unrelated code and comments untouched.
- Verify completion by running the commands above; never report an unrun or interrupted test suite as passing.

## Boundaries
- **Always**: update Pydantic/Zod schemas and targeted unit tests alongside API changes.
- **Ask First**: adding new runtime dependencies, altering public API contracts, or changing auth/permission logic.
- **Never**: hand-edit committed migration files (generate a new migration via Alembic/Prisma); run `pip` or `npm` instead of `uv`/`pnpm`.
```

---

## Archetype B: Monorepo / Multi-Stack Repository

**Priorities**: keep root `AGENTS.md` focused on shared commands and package routing. Put stack-specific rules inside nested `<pkg>/AGENTS.md` (each with a `CLAUDE.md` shim containing `@AGENTS.md`, or Claude Code will not load it) or `.claude/rules/` path-scoped files; include a compact passive docs index (Vercel pattern) for rapidly changing or non-obvious internal/framework docs.

```markdown
# AGENTS.md

## Workspace Topology (Read the package-local AGENTS.md before editing inside a directory)
| Path | Ownership | Stack | Local Guide |
| --- | --- | --- | --- |
| `apps/web/` | Customer web console | Next.js 16 / TS | `apps/web/AGENTS.md` |
| `services/billing/` | Billing service | Go 1.24 | `services/billing/AGENTS.md` |
| `packages/shared-types/` | Cross-service contracts | TS / Protobuf | `packages/shared-types/AGENTS.md` |

## Cross-Package Rules
- Dependency direction: `apps/*` and `services/*` may depend on `packages/*`; `packages/*` must never import from `apps/*` or `services/*`.
- Contract updates: after editing `packages/shared-types/`, run `pnpm codegen` and verify affected downstream packages build.
- Scoped verification (avoid blind full-repo test runs):
  - JS/TS: `pnpm turbo run typecheck test --filter=<pkg>...`
  - Go: `cd services/<name> && go test ./...`

## Compressed Docs Index (Read targeted files under `.docs/` on demand)
[Docs Index]|root:.docs
|01-auth:{jwt-flow.md,rbac-matrix.md}
|02-deploy:{canary-checklist.md,env-vars.md}
|03-gotchas:{prisma-pgbouncer.md,nextjs16-cache.md}
```

### Path-Scoped Rules Complement (Claude Code `.claude/rules/`)
When a rule applies across multiple packages only to specific file patterns, place it in `.claude/rules/<topic>.md` instead of the root file:

```markdown
---
paths:
  - "services/**/migrations/**"
  - "**/*.sql"
---
- Generate forward-compatible migrations only (expand-and-contract).
- Validate SQL with `sqlfluff lint` before finishing.
```

---

## Archetype C: Open-Source Library / SDK / CLI Tool

**Priorities**: public API stability, minimal runtime dependencies, machine-friendly CLI contracts, runnable examples.

```markdown
# AGENTS.md

## Purpose
Lightweight SDK and CLI consumed by both humans and automated agents. Public exports are versioned contracts.

## Verification Commands
- Full checks: `uv run pytest -q && uv run ruff check . && uv run mypy src/`
- CLI smoke check: `uv run <cli> --help && uv run <cli> status --json`

## Contract Invariants
- **Public API compatibility**: keep exported symbol signatures and return shapes in `src/<pkg>/__init__.py` backwards-compatible; deprecate with `DeprecationWarning` before removal.
- **Minimal dependencies**: keep core runtime dependencies flat; put optional integrations in `optional-dependencies`.
- **CLI contract**: support `--json` for structured output; suppress ANSI colors and spinners when stdout is not a TTY; write diagnostics to `stderr` and return non-zero exit codes on failure.
- **Runnable examples**: update `examples/` and `README.md` snippets whenever public usage changes, and verify every snippet executes cleanly.

## Conditional Reads
- Before adding a new subcommand or flag, read `docs/cli-design.md`.
- Before cutting a release or editing changelog/versioning, read `docs/release-process.md`.
```
