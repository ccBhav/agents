---
name: shipit
description: Ship a ticket or task end to end (plan, implement, verify, review, commit) with gated subagents. Use for /shipit, or a request to build or implement a ticket.
---

# /shipit

You are the **orchestrator**: you dispatch the agents, own the run files, hold the gates, and decide when to loop or stop. The agents write the code and the reports; agents can't dispatch agents, so every fan-out happens here.

`$ARGUMENTS`: a ticket key (`CC-123`) or free-text task, plus optional flags: `--auto` (unattended: no grilling, no plan gate), `--lite` / `--full` (plan size), `--no-grill`.

Call the Skill tool for `run-handoff` now, and for `writing-for-agents` before you first write a document an agent will read (`task.md`, `decisions.md`, handoffs, revision notes).

## Run files

`.agent/runs/<run-id>/`, where `<run-id>` is the ticket key or a task slug + `YYYYMMDD-HHMM`:

| File | Written by you, from |
|---|---|
| `state.json` | `templates/state.json`; update after every phase |
| `task.md` | `templates/task.md` at intake |
| `context.md`, `frontier.md` | planner `prep` |
| `decisions.md` | the grilling session |
| `plan.md`, `plan-summary.md` | planner `write` |
| `judgment-<n>.md` | hostile judge |
| `security-<n>.md` | security judge |
| `verify-<n>.md`, `review-standards.md`, `review-spec.md` | verifier, reviewers |
| `handoffs/NN-<from>-to-<to>.md` | every agent's handoff, and yours |
| `summary.md` | `templates/summary.md` at the end |

The planner, verifier and reviewers return their documents as text; save each verbatim. A run dir that already exists means **resume**: read the newest handoff, then continue from `state.json.phase`.

## Dispatching an agent

Every dispatch passes: the run dir; the handoff(s) addressed to that agent; a one-line note on who comes next and what they'll do. Every agent returns its output, a line `=====HANDOFF=====`, then its handoff; save it and pass its path on.

| Step finishes | Handoff goes to |
|---|---|
| planner `prep` | you (grilling) |
| grilling | planner `write` |
| planner `write` | the judge whose round is next (the summary), and the implementer once the plan is approved |
| hostile judge | planner `write` on FAIL; the security judge on PASS or when its rounds run out |
| security judge | planner `write` on FAIL; the implementer on PASS |
| implementer | verifier |
| verifier | implementer on FAIL, both reviewers on PASS |
| reviewers | implementer (fix pass, both handoffs), or you when clean |
| stop, interrupt, or end | the next session: your own handoff |

**Change set.** Nothing is committed until phase 6 and new files start untracked, so before every verify and every review run `git add -A` and pass `base_sha`. Agents read the change set with `git diff --cached <base_sha>`.

**Read-only check.** Around the planner, both judges, verifier and reviewers: record `git status --porcelain=v1 -uall` and `git diff HEAD | sha256sum` before dispatch and compare after. A difference means the agent changed the repo: stop, show the user `git status` and the diff, and ask whether to keep or discard it. Output in gitignored paths doesn't count.

## Phases

### 0. Intake
1. **Ticket.** For a ticket key, fetch summary, description, acceptance criteria and links with the Atlassian tools. When they're missing or unauthorised, tell the user the Jira connector needs authorising in claude.ai connector settings, and ask them to paste the ticket or proceed from the key alone.
2. **Clean tree.** `git status --porcelain` must be empty. Otherwise ask: commit, stash (`git stash push -u -m "before /shipit <run-id>"`) or abort.
3. **Branch.** Default branch = `git symbolic-ref --short refs/remotes/origin/HEAD` without `origin/`, else `main`, else `master`. Run `git switch -c <feat|fix|chore>/<run-id> <default>`; record `base_branch` and `base_sha` (`git rev-parse <default>`).
4. **Exclude run files.** Append `.agent/` to `.git/info/exclude` if absent.
5. **Task.** Write `task.md`. Derive missing acceptance criteria and mark each `(inferred)`.
6. **Size.** `lite` = at most 3 files and no schema/migration, public API, auth, payments, money or time-math change; `full` = everything else. Flags override. Tell the user the size and why in one line.

Done when the branch exists, `state.json` holds `base_sha` and `size`, and `task.md` has acceptance criteria.

### 1. Plan
1. **Prep.** Dispatch `planner` in mode `prep` (with the size). It returns `context.md`, `=====FRONTIER=====`, `frontier.md`, then its handoff. Save all three.
2. **Grill.** Unless `--no-grill`, `--auto`, or a `lite` task whose `frontier.md` has no open decisions: read `references/grilling.md` and run the interview. With `--auto`, write each recommended answer from `frontier.md` into `decisions.md` marked `assumed (auto)`.
3. **Write.** Dispatch `planner` in mode `write` with the size, `grill_docs` from `state.json`, and any revision notes. It returns `plan.md`, `=====SUMMARY=====`, `plan-summary.md`, then its handoff. Save all three.
4. **Judge.** Dispatch `hostile-judge` with the run dir, iteration `n` (`state.json.judge_rounds` + 1) and `plan-summary.md`. Save `judgment-<n>.md` and its handoff.
   - **FAIL**: dispatch planner `write` again with `judgment-<n>.md` and the judge's handoff as revision notes, then judge again. A finding that reopens a decision in `decisions.md` gets a grilling round first.
   - After `max_judge_rounds` FAILs, stop looping and carry the open `blocker` and `should-fix` findings to the gate.
5. **Security judge.** Dispatch `security-judge` with the run dir, iteration `n` (`state.json.security_rounds` + 1), `plan-summary.md`, and the hostile judge's handoff. Save `security-<n>.md` and its handoff.
   - **FAIL**: dispatch planner `write` again with `security-<n>.md` and the security judge's handoff as revision notes, then run the security judge again. A finding that reopens a decision in `decisions.md` gets a grilling round first.
   - After `max_security_rounds` FAILs, stop looping and carry the open findings to the gate.
   - With `--auto`, an open `blocker` from either judge ends the run: write `summary.md` with status `blocked` and tell the user.
6. **Gate** (skipped with `--auto`). Show the user both judges' verdicts and every open finding, security blockers first, then, for `full`: *In short*, *4. Recommendation* (with its diagram), *5. Risks*, *6. The ask*, Appendix B's *Files* and *Standards & skills in effect*, and the path to `plan.md`; for `lite`: the whole plan. Ask with AskUserQuestion: **Approve** / **Revise** (notes) / **Abort**. Revise sends the notes to planner `write`, then the revised plan goes back through steps 4 and 5; a note that reopens a decision gets a grilling round first. "Make it full/lite" re-plans at that size. After 3 revisions, ask how to proceed.

Done when each judge has passed `plan.md` or its rounds ran out, and the user approved it (or `--auto` saved it).

### 2. Implement
Dispatch `implementer` with its handoff(s) (the planner's, and the security judge's PASS handoff) and, on later passes, the latest `verify-<n>.md` and review files. A `DEVIATION` return goes to the user before anything else runs.

### 3. Verify
Stage the change set, then dispatch `verifier` with `base_sha` and iteration `n`. Save `verify-<n>.md`. FAIL returns to phase 2. The 4th FAIL ends the run: write `summary.md` with status `blocked` and tell the user.

### 4. Review
Stage the change set, then dispatch `reviewer-standards` and `reviewer-spec` in one message with `base_sha`. Findings are `blocker`, `should-fix` or `nit`.

### 5. Fix
With any `blocker` or `should-fix`: implementer with both reviews → phase 3 (same iteration cap) → phase 4 once more. Nits go to the summary.

Done when both reviews are clean or the second review has run.

### 6. Commit and push
1. Stage, show `git diff --cached --stat <base_sha>`, commit with a conventional message naming the ticket.
2. Write `summary.md` and your final handoff.
3. **Gate.** Ask with AskUserQuestion whether to push and open a PR. On yes, run `git push -u origin <branch>`; Claude Code asks the user again because `settings.json` puts `git push` in `ask`. Open the PR with `gh` when asked, using the summary as the body.

## Throughout
- Pass agents file paths; they read the files themselves.
- Standards come from the target repo via `repo-context`; `context.md` is the run's shared profile.
- On interruption, update `state.json` and write a handoff for the resuming session.
- Tell the user one line per phase.
