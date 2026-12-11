# AGENTS.md

## Scope
Personal Agent Skills repository compatible with `npx skills add Feynman724/agent-skills`.

## Structure
- `skills/<skill-name>/SKILL.md`: lean entry workflow with YAML frontmatter (`name`, `description`) and branch-triggered pointers.
- `skills/<skill-name>/references/*.md`: disclosed reference material loaded only when its branch triggers.

## Authoring Rules
- Keep each `SKILL.md` under 150 lines; push archetype templates, deep rubrics, and edge-case matrices into `references/`.
- Front-load trigger verbs and distinct branches in YAML `description`; omit `disable-model-invocation` only for skills the agent should discover autonomously.
- Write checkable completion criteria for every workflow step.
- Verify every internal Markdown link resolves to an existing file before committing.
- Update `README.md`'s skill catalog table whenever adding, renaming, or removing a skill.
