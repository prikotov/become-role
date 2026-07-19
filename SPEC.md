# become-role — specification

The contract `become-role` implements and that other tools/consumers can rely
on. The reference implementation is in this repo (PHP). The convention is
language-agnostic: any implementation that satisfies this spec produces
identical output for the same inputs.

## Goal

Let an agent **enter a role** (a markdown-defined persona) and discover that
role's **skills** as a standard, lazily-loaded catalog — without dumping every
available skill into context. Roles declare which skills they need; the
resolver expands the skill graph (with dependencies) and emits a compact
`<available_skills>` catalog the agent reads on demand.

## Filesystem convention

```text
<roles-dir>/<role>.<locale>.md      # role persona + frontmatter
<skills-dir>/<skill>/SKILL.md       # skill instructions + frontmatter
```

`<roles-dir>` and `<skills-dir>` are configurable (flags / ENV), with sensible
defaults: `./roles`, `./skills`, and `.agents/roles`, `.agents/skills` as
fallbacks.

## Role

**Name** (snake_case): `^[a-z0-9_]+$`, ≥1 char, must not start or end with `_`.
Derived from the filename: strip a trailing `.md`, then strip a trailing `.xx`
two-letter locale suffix.

**Filename**: `<role>.md` or `<role>.<locale>.md` (locale = exactly two
lowercase letters, e.g. `en`, `ru`).

**Resolution** (by role name): prefer `<role>.<preferred-locale>.md`, then
`<role>.md`, then the first `<role>.*.md` found. Default preferred locale: `en`
(configurable). *The source module in task-orchestrator hard-codes `ru`; this
standalone defaults to `en` — see Open decisions.*

**Frontmatter (YAML)**:

| field | required | type | meaning |
|---|---|---|---|
| `skills` | no | list\<string\> | skill names this role can use. Absent/empty → role has no skills. |

Everything else in frontmatter and the file body (personality, expertise,
style, checklists) is **opaque** to the resolver — the agent reads the role
file itself via the returned path.

## Skill

**Name** (Agent Skills spec, agentskills.io): `^[a-z0-9-]+$`, 1–64 chars, no
leading/trailing hyphen, no consecutive hyphens. Resolved from frontmatter
`name`, with fallback to the parent directory name (as pi/codex do).

**Location**: `<skills-dir>/<skill-name>/SKILL.md`. Missing file → fail-fast.

**Frontmatter (YAML)**:

| field | required | type | meaning |
|---|---|---|---|
| `name` | no | string | skill name; fallback = directory name. Must validate as a skill name. |
| `description` | **yes** | non-empty string | what the skill does / when to apply. Missing/empty → fail-fast. |
| `depends_on` | no | list\<string\> | skill names this skill requires. |

The `SKILL.md` body (and sibling `scripts/`, `references/`) is **opaque** to
the resolver — the agent reads it on demand.

## Resolver semantics

Given a role name (or a role file path):

1. Resolve the role file (above). Not found → fail-fast (non-zero exit).
2. Parse role frontmatter → `skills:` list (in declared order).
3. Expand the skill graph by DFS over each skill's `depends_on`:
   - **Topological order**: a skill's dependencies are emitted **before** the
     skill itself.
   - **Dedup by name**: first occurrence wins (consistent with agentskills.io
     first-found-wins).
   - **Cycle detection**: `A → B → A` → fail-fast.
   - **Missing skill**: no `<dir>/SKILL.md`, or no `description` → fail-fast.
4. Emit output (below).

## Output

Written to **stdout**. Default format (English / pi-canonical):

```text
Role: <role-name>
Role file: <path-to-role-file-relative-to-base-path>

<catalog-header>

<available_skills>
  <skill>
    <name>…</name>
    <description>…</description>
    <location>…absolute path to SKILL.md…</location>
  </skill>
  …
</available_skills>
```

- `Role file` is relative to the configurable base path (default: cwd / project
  root).
- `location` is the **absolute** path to the skill's `SKILL.md`.
- All values are XML-escaped (`& < > " '`).
- If the role has no skills, the `<available_skills>` block and its header are
  omitted; only the `Role:` and `Role file:` lines are printed.
- On any fail-fast condition the exit code is non-zero and a diagnostic goes to
  **stderr**; nothing useful is printed to stdout. The agent must stop and
  report the error rather than guess.

## Exit codes

- `0` — success.
- `1` — role not found / skill not found / missing `description` / circular
  `depends_on` / invalid name / bad frontmatter.

## Open decisions (resolve during implementation)

1. **Preferred-locale default**: `en` (standalone) vs `ru` (task-orchestrator).
   Plan: default `en`, configurable via `--locale` / `BECOME_ROLE_LOCALE`.
2. **Output language**: English (pi-canonical, cross-tool familiarity) vs
   Russian (current source strings). Plan: English default; the Russian strings
   in the source are a localization, not semantics.
3. **Base path** for the relative `Role file:` line: cwd vs project-root
   detection (walk up to nearest `.git` / `composer.json` / `.agents`).
4. **Machine-readable output**: keep a `--format=json`
   (`{role, role_file, skills[]}`) for non-LLM consumers and testing.
5. **Skill name precedence** when frontmatter `name` differs from the dir:
   frontmatter wins, directory is fallback (matches source). Keep.
