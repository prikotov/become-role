# become-role

> Enter an agent role and declare its lazily-loaded skills as a standard catalog.

`become-role` is a tiny, fail-fast CLI that resolves a **role** (a markdown
persona) and the **skills** that role declares — expanding the skill dependency
graph and emitting a compact `<available_skills>` catalog an agent reads on
demand.

It is a **convention** (roles + skills as markdown with YAML frontmatter) plus
a small resolver. The convention is language- and agent-agnostic: it works with
pi, codex, Claude Code, or any agent that can read files and follow a catalog.

**Status: WIP — scaffolding.** The resolver is being extracted from
[`task-orchestrator`](https://github.com/prikotov/task-orchestrator)'s
`AgentRole` module (PHP, fully tested). See [`SPEC.md`](SPEC.md) for the
contract and the [roadmap](#roadmap) below.

## Why

Dumping every available skill into an agent's context is noisy. Letting each
**role** declare exactly the skills it needs — and resolving their dependencies
into a lazily-loaded catalog — keeps context focused per role, while skills
stay isolated on disk (not globally auto-loaded).

## Install

> Self-contained binaries (no PHP needed) will ship via `static-php-cli`/`micro`
> once v0.1 is tagged. For now, from source:

```bash
git clone https://github.com/prikotov/become-role.git && cd become-role
composer install
bin/become-role <role|file>
```

## Quick example

```
examples/
  roles/reviewer.md              # persona; declares skills: [deep-review]
  skills/deep-review/SKILL.md    # depends_on: [style-check]
  skills/style-check/SKILL.md
```

```bash
bin/become-role reviewer --roles-dir=examples/roles --skills-dir=examples/skills
```

→ prints the reviewer's role file path plus an `<available_skills>` catalog
with `style-check` **first** (it's a dependency of `deep-review`), then
`deep-review`.

## Roadmap

- [ ] Extract resolver from `task-orchestrator` (`symfony/yaml` + `symfony/console`).
- [ ] Port the test suite + fixtures (reused verbatim from source).
- [ ] Resolve [open decisions](SPEC.md#open-decisions-resolve-during-implementation) in `SPEC.md` (locale default, output language, base path).
- [ ] GitHub Actions: tests.
- [ ] Ship self-contained binaries via `static-php-cli` (`micro` SAPI) for linux/macos/windows × x86_64/arm64.

## License

MIT. See [`LICENSE`](LICENSE).
