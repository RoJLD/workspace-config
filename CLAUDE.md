# VScode Workspace — Engineering Rules

This file applies to **every project under `C:\Users\rdenis\VScode\`**. Projects
may add their own `CLAUDE.md` for more specific rules — those override these
defaults when they conflict.

## Specs discipline (mandatory before any writing-plans run)

Specs are the durable record of *why* and *what* a feature is. Plans are
the throwaway execution scripts for *how*. Plans get deleted; specs live
forever and accrete into the project's design documentation.

### When you must write a spec

Before invoking the `superpowers:writing-plans` skill (or otherwise
drafting an implementation plan) for any feature, refactor, or
architectural change, you MUST first write or update a `specs.md`-style
file. A spec is required when:

- The change affects more than one file or one module's public surface.
- The change introduces a new concept, endpoint, component, or data flow.
- The change is something the user described in 2+ sentences of intent.
- You are about to use `writing-plans`, `brainstorming`, or
  `subagent-driven-development`.

Bug fixes, one-line tweaks, doc fixes, and dependency bumps do NOT need a
spec — go straight to the change.

### Where specs live and how they are named

| Project | Spec directory |
|---|---|
| gitnexus, hmm_studio, plane, repo-template | `docs/superpowers/specs/` |
| Any other project | `docs/specs/` (create if missing) |

Filename pattern: **`YYYY-MM-DD-<kebab-slug>.md`** (e.g.
`2026-05-26-cicd-test-pyramid-design.md`). The date is the date the spec
was *first written*, never updated when the spec is revised.

### What a spec must contain

A spec is not a plan. It answers:

1. **Context / problem** — what triggered this work, what's broken or
   missing today.
2. **Goal** — what success looks like in one paragraph.
3. **Design** — the chosen approach, the alternatives considered, and
   *why* the chosen one won (this is the part that survives — future-you
   needs the reasoning, not just the outcome).
4. **Scope boundaries** — what is explicitly out of scope.
5. **Open questions** — items the user must resolve before the plan runs.

Keep specs concise (1–3 pages typical). They are the design
documentation — not the user manual, not the implementation log.

### Historicization rule (never delete a spec)

- **Specs are append-only history.** Once written, a spec stays in the
  specs directory forever, even after the feature ships or is removed.
  They are the audit trail of design decisions.
- **Don't rewrite history.** If a shipped feature changes substantially,
  do NOT silently rewrite the original spec. Either:
  - **Amend in place** with a dated `## Update YYYY-MM-DD — <reason>`
    section at the bottom (for clarifications, corrections, scope creep
    you discovered late), OR
  - **Write a successor spec** (`YYYY-MM-DD-<slug>-v2.md` or a new
    slug) that links back to the original (`Supersedes:
    2026-05-22-foo.md`) for genuine redesigns.
- **Status front-matter** (optional but encouraged): mark superseded
  specs at the top — `Status: superseded by 2026-06-01-foo-v2.md`.

### Maintenance rule (specs track reality)

- When a feature changes, **the relevant spec is updated in the same
  PR/commit as the code change** (same way `INVENTORY.md` and
  `ROADMAP.md` are). A code change without the spec update is an
  incomplete change.
- If a spec becomes wrong and you don't have time to fix it, add a
  `> ⚠️ STALE — see <reason>` banner at the top rather than leaving
  silent rot.
- Tag specs that describe the current state (vs. historical decisions)
  with `Status: current` so it's obvious what's load-bearing.

### Plans vs. specs (don't confuse them)

| | Spec | Plan |
|---|---|---|
| Question | Why & what | How & in what order |
| Audience | Future-you, reviewer | Implementing agent |
| Lifetime | Forever (historicized) | Deleted after execution |
| Updated when | Feature changes | Never (rewrite) |
| Lives in | `docs/superpowers/specs/` | `docs/superpowers/plans/` |

The `writing-plans` skill produces the plan. This rule says: write the
spec *first*, then write the plan that implements it.

## Feature changelog discipline

When you ship a feature (anything bigger than a one-line tweak or a bug fix):

1. **Update the project's roadmap** if one exists (`ROADMAP.md`,
   `docs/roadmap.md`, or whatever the project uses).
   - Mark the item ✅ if it was already planned.
   - Add it to the "Already shipped" / "Déjà livré" table.
   - Don't silently extend scope without recording the new line.

2. **Update the project's inventory** if one exists (`INVENTORY.md`,
   `docs/inventory.md`). The inventory is the long-form "what does this
   project contain" reference — new endpoints, new components, new build
   steps all belong there.

3. **If neither exists**, don't invent them just for this. But if the
   project is non-trivial and the user is adding multiple features over
   time, propose creating a ROADMAP.md as part of the work.

## Tests + CI/CD

When you ship a feature, test coverage is part of the feature — not a
follow-up. The rules below are non-negotiable when a test/CI structure
already exists; absent one, flag the gap rather than invent one.

### Adding tests for new code

- **If a test suite exists**, add tests covering the new code paths in
  the same commit / PR as the feature. A feature shipped without tests
  into a project with a green baseline is a regression of the baseline.
- **Integrate into the existing structure** — don't create parallel
  test infrastructure (new framework, new runner, new directory layout)
  unless the existing one genuinely can't cover the new code. If the
  project has `tests/unit/`, `tests/integ/`, `tests/e2e/`, the new
  tests go in the matching tier. If the project has fixtures, reuse
  them. If a helper exists, extend it.
- **Match the existing tier**: pure logic → unit test, endpoint/IO →
  integration test, full user flow → e2e. Don't write an e2e for a pure
  function or a unit test for something that only fails under real I/O.

### Wiring into CI/CD

- **If a CI/CD pipeline exists** (GitHub Actions, GitLab CI, `Makefile`
  targets, `package.json` scripts, `noxfile.py`, etc.), make sure the
  new tests run in an existing job. Add a new job only when the test
  needs an environment the current jobs don't provide (e.g. a Docker
  service, a GPU runner, a secret).
- **If a test plan / pyramid spec exists** (e.g. `docs/plans/*-cicd-*`),
  the feature's tests must land in the matching pyramid section. Don't
  invent a new section silently — if the feature requires one, propose
  the addition first.
- **If neither test suite nor CI exists**, flag the gap in your
  end-of-task summary rather than silently letting tech debt accumulate.
  Don't invent a CI just for one feature unless asked.

## Commit identity (mandatory across all projects)

**Every commit in any repo under `C:\Users\rdenis\VScode\` MUST use the
GitHub identity**, not the Alten work email.

| Field | Value |
|---|---|
| `user.email` | `roblastar@live.fr` |
| `user.name` | `Robin DENIS` |

The default git config on this machine (system-level) resolves to
`robin.denis@alten.com` — that's the work account. We do NOT want that
email on personal/open-source projects (gitnexus, hmm_studio, plane,
Experiment.Crypto.*, repo-template, Tools/*).

Per-project setup is in `.git/config` (local) — already done for
gitnexus, plane, hmm_studio as of 2026-05-26. Any NEW repo cloned under
this workspace should immediately get:

```bash
git config user.email "roblastar@live.fr"
git config user.name "Robin DENIS"
```

Sanity-check before any commit:
```bash
git config user.email   # must print roblastar@live.fr
git var GIT_AUTHOR_IDENT  # confirm full identity git would use
```

If a commit was accidentally made with `robin.denis@alten.com`, **stop
immediately** — don't push. Either amend (if unpushed) or rewrite +
force-push (if pushed) to restore the correct identity. The history of
gitnexus + hmm_studio was rewritten on 2026-05-26 for this reason; don't
reintroduce the leak.

**Exception:** if a project under this workspace is genuinely an Alten
work project (clear from the remote URL or context), that project's own
`CLAUDE.md` may override this rule. Today there is no such project.

## Commit hygiene (defaults — projects can override)

- Local repos: prefer one commit per logical feature with a descriptive
  body. Never `--amend` to a pushed commit.
- Never run destructive git operations (`reset --hard`, `push --force`,
  `branch -D`) without explicit user authorization.
- Never bypass hooks (`--no-verify`) unless explicitly asked.
