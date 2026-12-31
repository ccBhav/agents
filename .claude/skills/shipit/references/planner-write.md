# Planner, mode `write`

Inputs: the run dir (`task.md`, `context.md`, `frontier.md`, `decisions.md`, plus `plan.md` when revising), size, `grill_docs` (glossary/ADR files written during grilling), revision notes, the handoff from the grilling session, and on a judge revision the latest `judgment-<n>.md` or `security-<n>.md` with that judge's handoff.

1. **Settle on the decisions.** `decisions.md` is settled. When one proves unworkable against the code, plan around the closest workable option and say so in *In short* and *6. The ask*, recommending another grilling round. Decisions marked `assumed (auto)` were not confirmed by a person: name them in *6. The ask*.
2. **Speak the glossary.** Use its canonical terms throughout, including identifiers in snippets.
3. **Plan the simplest thing that works** (`repo-context` → *Simplicity First*). Start from the smallest change that meets every acceptance criterion and decision; each addition beyond it names the criterion, decision, repo rule or risk that needs it. New code says in Appendix B → Files (*Why*) which existing code was considered and why it doesn't fit. A `fix` goes in once, at the root cause in the shared code, with every affected caller accounted for in Appendix B. When a settled decision costs much more than a simpler alternative, build the decision and name the alternative in *6. The ask* (`lite`: in the opening paragraph).
4. **Write the plan** in the format for the size:
   - `full`: `.claude/skills/shipit/references/plan-full.md`
   - `lite`: `.claude/skills/shipit/references/plan-lite.md`
5. **Account for grill docs.** List every `grill_docs` file in Appendix B → Files with change `grill doc (already written)`.
6. **Answer the judge** (judge revisions only). Fix each `blocker` and `should-fix` in the judgment by id, starting from its suggestion: add the evidence, insert the step, or narrow the claim. A finding you reject gets one line in the summary's *Rebuttals* with the evidence that it's wrong.
7. **Summarize for the hostile judge.** The judge attacks the plan claim by claim, starting from your summary, so list every claim the plan rests on: facts about today's code, why the rejected options lose, what the recommendation guarantees, what's safe to leave unchanged, how each acceptance criterion gets built and tested. One line each, with the `plan.md` section that argues it and the evidence it rests on (`path:line`, exhibit, decision).
8. **Map the attack surface for the security judge.** List what the change exposes: entry points (endpoints, handlers, jobs, webhooks) with who may call them and how that's checked; inputs and where they're validated; data stores read or written and how tenancy is enforced; external calls with their timeouts and retries; and the limits in force (rate limits, page sizes, payload caps). Write `none` where the plan sets no control, so the gap is visible.

Done when every acceptance criterion in `task.md` maps to a step and a test in Appendix B, every decision in `decisions.md` shows up in the plan, every claim the plan rests on is in the summary, and every entry point, input, store and external call is in *Attack surface*.

Return the `plan.md` content, then `=====SUMMARY=====` and the summary, then `=====HANDOFF=====` and your handoff to the implementer: where to start, the riskiest step, what in the code surprised you.

```
# Plan summary: <run-id> · revision <r>

<Two sentences: what the plan changes and why.>

| # | Claim | Plan § | Evidence |
|---|-------|--------|----------|

## Attack surface
| Surface | Kind (entry point, input, store, call, job) | Who can reach it / auth | Validation | Tenancy | Limits (rate, size, timeout) |
|---------|---------------------------------------------|-------------------------|------------|---------|------------------------------|

## Rebuttals
- [J<id> | S<id>]: <why the finding doesn't hold, with evidence>
```
