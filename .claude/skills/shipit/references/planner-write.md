# Planner, mode `write`

Inputs: the run dir (`task.md`, `context.md`, `frontier.md`, `decisions.md`, plus `plan.md` when revising), size, `grill_docs` (glossary/ADR files written during grilling), revision notes, the handoff from the grilling session, and on a judge revision the latest `judgment-<n>.md` with the hostile judge's handoff.

1. **Settle on the decisions.** `decisions.md` is settled. When one proves unworkable against the code, plan around the closest workable option and say so in *In short* and *6. The ask*, recommending another grilling round. Decisions marked `assumed (auto)` were not confirmed by a person: name them in *6. The ask*.
2. **Speak the glossary.** Use its canonical terms throughout, including identifiers in snippets.
3. **Write the plan** in the format for the size:
   - `full`: `.claude/skills/shipit/references/plan-full.md`
   - `lite`: `.claude/skills/shipit/references/plan-lite.md`
4. **Account for grill docs.** List every `grill_docs` file in Appendix B → Files with change `grill doc (already written)`.
5. **Answer the judge** (judge revisions only). Fix each `blocker` and `should-fix` in `judgment-<n>.md` by id, starting from its suggestion: add the evidence, insert the step, or narrow the claim. A finding you reject gets one line in the summary's *Rebuttals* with the evidence that it's wrong.
6. **Summarize for the hostile judge.** The judge attacks the plan claim by claim, starting from your summary, so list every claim the plan rests on: facts about today's code, why the rejected options lose, what the recommendation guarantees, what's safe to leave unchanged, how each acceptance criterion gets built and tested. One line each, with the `plan.md` section that argues it and the evidence it rests on (`path:line`, exhibit, decision).

Done when every acceptance criterion in `task.md` maps to a step and a test in Appendix B, every decision in `decisions.md` shows up in the plan, and every claim the plan rests on is in the summary.

Return the `plan.md` content, then `=====SUMMARY=====` and the summary, then `=====HANDOFF=====` and your handoff to the implementer: where to start, the riskiest step, what in the code surprised you.

```
# Plan summary: <run-id> · revision <r>

<Two sentences: what the plan changes and why.>

| # | Claim | Plan § | Evidence |
|---|-------|--------|----------|

## Rebuttals
- [J<id>]: <why the finding doesn't hold, with evidence>
```
