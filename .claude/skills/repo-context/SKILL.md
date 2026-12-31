---
name: repo-context
description: Learn a repo's standards, commands and skills before planning, coding, verifying or reviewing in it. Preloaded by /shipit agents; use at the start of work in an unfamiliar repo.
---

# Repo context

Learn the repo's conventions from the repo, then follow them.

1. **Cached profile.** When the run dir has `context.md`, read it and go to step 4, re-discovering only paths it doesn't cover.
2. **Rules, highest priority first** (higher wins on conflict):
   1. `CLAUDE.md` / `AGENTS.md` at the root, and nested ones in directories you'll touch (nested wins for its subtree).
   2. `.claude/rules/`, `docs/adr/`, `docs/architecture*`, `CONTRIBUTING.md`, `STYLEGUIDE.md`, and the domain glossary: `GLOSSARY.md`, the context's glossary via `GLOSSARY-MAP.md`, or a `CONTEXT.md` glossary. Use its canonical terms.
   3. Tooling config, the enforced truth: package scripts, tsconfig, linter/formatter config, `pyproject.toml`, `Makefile`, `go.mod`, `.editorconfig`, CI workflows.
   4. The code: 2–3 recent, well-tested files in the module you're changing. With nothing written down, their shape is the convention.
3. **Skills.** Read the `description` of each skill in `.claude/skills/`, plus your user and plugin skills. Call the Skill tool for each one whose description matches the task's domain, before starting the work. Count skills about building or reviewing code; output-format skills (docx, pptx…) are for documents.
4. **Profile.** The planner produces this as `context.md`; other agents confirm it:

```
# Repo context
Stack: <language, framework, db, test runner>
Commands (check-only):
  typecheck: <cmd | none>
  lint: <cmd>
  test: <cmd>   single file: <cmd>
  build: <cmd | none>
  integration: <cmd | none>   safe locally: yes (isolated DB/containers/mocks) | no | unknown
Layering: <how code is organised>
Standards (source → rule):
  - CLAUDE.md → ...
Skills in effect: <name: why>
Gaps: <what nothing defines, and the default used>
```

5. **Defaults, for gaps only** (list each under Gaps): match the surrounding code's naming, errors and test style; authorisation on every new entry point; queries scoped to the caller's tenant/account in multi-tenant repos; input validated at the boundary; secrets and PII kept out of logs; time stored in UTC and converted at the edges; a test for every behaviour change.

A repo convention you'd do differently stays as it is; record it as a follow-up.

Done when every command in the profile came from the repo and every rule has a source.

## Simplicity First

**The minimum code that solves the problem.** Plan, build and review to this bar:

- Go down the **reuse ladder** once you understand the code involved, and stop at the first rung that fully works:
  1. Leave it out: nothing requires it.
  2. Reuse what this codebase already has: a helper, component, service or pattern.
  3. Use the standard library or a platform feature.
  4. Use a dependency that's already installed.
  5. Write the minimum new code.
- Every feature, option and config flag traces to an acceptance criterion, a decision in `decisions.md`, or a repo rule.
- Keep code concrete: a layer (interface, wrapper, factory, base class, generic) needs a second user today, or a repo layering rule that calls for it. A function that gives complex logic a clear name earns its place with one caller.
- Error handling covers failures that can actually happen.
- When 50 lines would do the work of 200, write the 50.

The test: would a senior engineer call this overcomplicated? If so, simplify.

Required work is never the excess: tests for acceptance criteria, validation at trust boundaries, and the controls the security judge asked for all stay.

## Readable Code

**A reader follows it top to bottom without holding conditions in their head.** For code you write or change:

- Handle the exceptional cases first and return early, so the main path stays at the outer level. Checks with different outcomes stay separate (401 for not logged in, 403 for not allowed).
- Pull a condition or block the reader has to decode into a function named for what it means.
- Name things for what they hold or do, in words a new teammate would know.
- Keep one copy of logic that must change together. Lookalikes with different reasons to change stay apart.
- Judge a function by its complexity, not its length: split tangled logic, leave long flat code (a plain `switch`, a list of steps) whole.
- Keep the fixed text of a log or error message on one line, so searching the code for it finds it.
- Comment why, not how: a constraint, a workaround, a surprising choice. When the how needs explaining, make the code clearer.

## Surgical Changes

**Every changed line traces to the task**, inside planned files too:

- Edit only the lines the task needs; neighbouring code, comments, names, types and formatting stay as they are.
- Remove the imports, variables and functions your own change orphaned. Dead code that was already there stays.
- Report unrelated problems as follow-ups.
