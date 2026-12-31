# Agent workflow scaffold — /shipit

Repo-agnostic orchestrator–worker pattern for Claude Code. Agents learn each repo's standards, commands and skills at run time.

```
/shipit CC-123
  intake ─► planner(prep) ─► GRILL with you ─► planner(write) ─► hostile-judge ─► security-judge ─► [GATE: approve plan]
            frontier.md      glossary · ADRs    plan.md           judgment-n.md     security-n.md
                             decisions.md       plan-summary.md      │ FAIL (≤2)        │ FAIL (≤2)
                                                      ▲──────────────┴──────────────────┘
     ─► implementer ─► verifier ──FAIL (≤3)──► implementer
                          │ PASS
                          ▼
        reviewer-standards ║ reviewer-spec (parallel) ─► fix pass (once)
                          ▼
        commit ─► summary.md ─► [GATE: push]  (+ Claude Code's own push prompt)

state: .agent/runs/<run-id>/{state.json, task, context, frontier, decisions, plan, plan-summary, judgment-n, security-n, verify-n, review-*, summary, handoffs/}
```

## Design choices
- **Orchestrator in the main session** — subagents can't spawn subagents, so fan-out and loops live in the skill.
- **File-based handoffs** — agents pass paths, not content. Keeps each context small and makes runs resumable/auditable.
- **Bounded loops** — 2 plan↔judge rounds per judge, 3 implement↔verify iterations, 3 plan revisions, 1 re-review. Then stop and escalate.
- **Review sees everything**: nothing is committed until handoff, so before each verify and review the orchestrator stages the change set (`git add -A`) and agents read `git diff --cached <base_sha>`, which includes new files. Run files are kept out of git via `.git/info/exclude`.
- **Enforced read-only**: planner, both judges, verifier and reviewers have Edit/Write disallowed and return their reports for the orchestrator to save. The orchestrator also snapshots `git status` + diff around each one and stops if anything changed.
- **Clean start**: intake refuses a dirty working tree and branches from the default branch.
- **Separation of duties** — planner and reviewers are read-only; verifier never edits; implementer can't leave the plan's file list without reporting a deviation.
- **Repo-adaptive** — every agent preloads the `repo-context` skill: read CLAUDE.md/AGENTS.md (nested too), docs, tooling config and nearby code; invoke matching repo skills via the Skill tool. The planner writes `context.md` once per run so all agents share the same standards.
- **Grill before planning** ([grill-with-docs](https://www.aihero.dev/skills-grill-with-docs) by Matt Pocock): the planner first maps the open design decisions (`frontier.md`, facts already looked up); `/shipit` then interviews you round by round using the `grilling` and `domain-modeling` skills, writes resolved terms to `GLOSSARY.md` and hard-to-reverse decisions as ADRs in `docs/adr/`, and saves every answer in `decisions.md`. The planner writes the plan from those decisions. Skipped with `--no-grill` or `--auto`, and for lite tasks with nothing to decide.
- **Handoffs between agents** ([handoff](https://www.aihero.dev/skills-handoff)): every agent starts by reading the handoff addressed to it and ends with one for the next step, written per `handoff/SKILL.md` via the preloaded `run-handoff` skill (returned to the orchestrator and saved in `.agent/runs/<id>/handoffs/` instead of `$TMPDIR`, so runs stay resumable). Handoffs point at run files, code and diffs instead of copying them, list the skills the next agent should load, and redact secrets. The orchestrator writes them too: after grilling, on interruption, and at the end of the run.
- **Writing for agents** ([writing-for-agents](https://www.aihero.dev/skills-writing-for-agents)): every document an agent reads (handoffs, `task.md`, `decisions.md`, `context.md`, `frontier.md`, the plan's execution appendix) is written by it, and the workflow's own agent and skill files were rewritten by it. Agents load it on demand just before writing for another agent, rather than at startup. Material only some runs need (grilling, each planner mode, each plan format) lives in `skills/shipit/references/` and is read only when that branch runs; every step ends on a "Done when…" criterion.
- **Hostile judge before the gate**: planner `write` returns `plan.md` with a summary listing every claim the plan rests on, each pointing to its section and evidence. The read-only `hostile-judge` treats each claim as wrong until the code, `task.md` or `decisions.md` proves it, and reports weak claims, logic leaps, missing steps and overbuild with evidence and a suggested fix. A FAIL sends the judgment back to the planner (2 rounds at most); open findings after that are shown at the plan gate, and with `--auto` an open blocker stops the run.
- **Security judge after the hostile judge**: the planner's summary also maps the change's *attack surface* (entry points, inputs, stores, external calls, limits, with `none` where no control exists). The read-only `security-judge` attacks it as an abusive user, a hostile tenant, a slow dependency and a traffic spike would, for **security** (auth, tenancy, injection, secrets, data exposure), **safety** (destructive migrations, idempotency, races, rollback) and **runtime** flaws (rate limiting, timeouts, retries, unbounded queries, N+1, backpressure). Each finding names the control to add, with values, and the test that proves it. Same loop, cap and `--auto` rule as the hostile judge.
- **Simplicity First** (adapted from [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)): the minimum code that solves the problem. The rule is defined once, in `repo-context`, and applied at four points: the planner starts from the smallest change that meets the criteria, the hostile judge flags *overbuild*, the implementer takes the simpler version when one fits the plan, and `reviewer-standards` flags overcomplicated code. Tests, boundary validation and the security judge's controls are never cut as excess.
- **Surgical Changes** (same source): every changed line traces to the task, inside planned files too. Defined in `repo-context`; the implementer keeps to it and reports unrelated problems instead of fixing them, and `reviewer-standards` flags drive-by edits.
- **Reproduce first** (same source): for a `fix`, the implementer writes a test that fails because of the bug before changing the code, and records the red run in its handoff, where `reviewer-spec` checks it.
- **Reuse ladder, root-cause fixes, concrete cases** (adapted from [ponytail](https://github.com/DietrichGebert/ponytail)): before new code, agents stop at the first option that works: leave it out, reuse the codebase, standard library or platform, installed dependency, then the minimum new code. For a `fix`, the planner traces the root cause and every caller, and plans one fix in the shared code. Reviewers drop any finding that can't name a concrete case.
- **Readable Code** (after [The 3 Laws of Writing Readable Code](https://www.youtube.com/watch?v=-AzSRHiV9Cc) and [Linus's Laws of Writing Readable Code](https://www.youtube.com/watch?v=d6PG6xdoU4c)): early returns over deep nesting, complex logic behind a clear name, one copy of logic that must change together, functions judged by complexity rather than length, searchable log and error text, and comments that say why. Defined in `repo-context`; `reviewer-standards` checks it in new or changed code only.
- **Lite or full plans**: intake sizes the task. *Lite* (≤ 3 files, no schema/API/auth/money/time-math changes) gets a short plan in the repo's language only; *full* gets the six-pager. Override with `--lite` / `--full`.
- **Six-pager plans with diagrams** ([six-pager-narrative](https://www.skillsdirectory.com/skills/amey-thakur-six-pager-narrative)): after the decisions are made, the planner writes `plan.md` as a narrative that runs situation → complication → options → recommendation → the ask, in plain language with Mermaid diagrams of today and the proposed design. All technical detail goes in appendices: A = code in TypeScript, JavaScript and Go with "how it works" examples; B = the implementer's execution plan; C = exhibits (every number the narrative cites); D = technical spec (schema, API contracts, migrations, flags, errors); E = references.
- **Model tiering** — opus for planning, judging and review (judgment), sonnet for implementation, haiku for running checks.
- **Permissions do the real work**: only named check scripts are pre-approved (no blanket `npm run:*`); `git push`, `git stash` and `gh pr create` always trigger Claude Code's own prompt, so a push needs your yes even after the handoff gate.
- **Guard hook (a seatbelt, not a sandbox)**: blocks recursive force deletes in any spelling, `find -delete`, force-push and remote branch deletes, `reset --hard`, `clean -f`, discard-all checkouts, history rewrites, destructive Mongo/SQL, publish, `curl | sh`, and any command or file access naming `.env*` (except `.example`/`.sample`/`.template`) or key files. For stronger isolation, run `/shipit` in a separate git worktree.
- **Safe test runs**: the planner never runs tests; the verifier uses check-only commands (no `--fix`, no snapshot updates) and runs integration tests only when `context.md` marks them safe locally (isolated DB or containers).

## Layout
```
CLAUDE.snippet.md                 # snippet to APPEND to the target repo's CLAUDE.md
.claude/
  settings.json                   # permissions + PreToolUse hook
  hooks/guard.mjs
  agents/
    planner.md                    # read-only → plan.md + plan-summary.md
    hostile-judge.md              # read-only → judgment-n.md (attacks the plan's reasoning)
    security-judge.md             # read-only → security-n.md (security, safety, runtime)
    implementer.md                # code + tests
    verifier.md                   # runs gates → verify-n.md
    reviewer-standards.md         # how it's written
    reviewer-spec.md              # does it meet the task
  skills/repo-context/SKILL.md    # discovery protocol, preloaded by all agents
  skills/run-handoff/SKILL.md     # how agents read/write handoffs (preloaded by all)
  skills/grill-with-docs/ grilling/ domain-modeling/ handoff/ writing-for-agents/   # Matt Pocock's skills (MIT)
  skills/six-pager-narrative/      # Amey Thakur & Archit Konde (MIT)
  skills/pre-release-plan/        # pre-release tasks per ticket and env, with proof (needs show-me-how, from ccBhav/skills)
  skills/THIRD_PARTY_NOTICES.md
  skills/shipit/
    references/                   # grilling, planner-prep/-write, plan-full/-lite: read only when needed
    SKILL.md                      # the orchestrator
    templates/{state.json,task.md,summary.md}
.agent/runs/                      # per-run state (gitignore this)
```

## Install

Matt Pocock's skills (`grill-with-docs`, `grilling`, `domain-modeling`, `handoff`, `writing-for-agents`) and Amey Thakur's `six-pager-narrative` are bundled in `.claude/skills/`, copied from [mattpocock/skills](https://github.com/mattpocock/skills) and Amey Thakur (both MIT), unmodified except `grilling`, which asks its rounds on a visual page; see `.claude/skills/THIRD_PARTY_NOTICES.md`. Copying `.claude/` installs them with everything else.

1. Copy `.claude/` and `.agent/` into the repo root; append `CLAUDE.snippet.md` to the repo's own CLAUDE.md. (Or put `.claude/agents` + `.claude/skills` in `~/.claude/` to use across every repo.)
2. `echo ".agent/runs/*" >> .gitignore && echo "!.agent/runs/.gitkeep" >> .gitignore`
3. Optional: add a Commands section to the repo's CLAUDE.md — otherwise agents derive commands from package.json / Makefile / CI.
4. Run `/shipit <small ticket>` as a smoke test. Add `--auto` to skip the plan gate.

## Notes
- Ticket intake (`/shipit CC-123`) needs the Atlassian connector authorised in claude.ai connector settings. Without it, `/shipit` asks you to paste the ticket instead of guessing.
