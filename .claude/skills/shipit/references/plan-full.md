# Full plan: six-pager narrative with diagrams

Call the Skill tool for `six-pager-narrative` and write the narrative by it: an argument in paragraphs that moves from situation to complication, options, recommendation, and lands on a specific ask. Three /shipit adaptations, which win where they differ from the skill:

| six-pager-narrative | In /shipit |
|---|---|
| Prose only, charts in the appendix | **Diagrams in the narrative.** The user reads pictures first. Show how things work with Mermaid diagrams beside the prose: at least one *today* and one *proposed* (or one before/after). Number charts and data still go to Appendix C. |
| Written for a leadership review | **Plain language.** Write for a teammate who joined last week: everyday words, sentences of about 20 words or fewer, active voice, the glossary's terms, each necessary technical term explained in a few words the first time. Anything that needs more than that goes to Appendix D. |
| Silent reading, margin comments, debate | The plan gate is the silent read; the user's Revise notes are the margin comments; a note that reopens a decision goes back to grilling. |

## The narrative

- **Length.** At most six pages; aim for 1,000–2,500 words. Shorter is better when the argument is complete.
- **Paragraphs.** Each claim is a sentence saying what changes, by how much, and why. Diagrams carry structure; prose carries reasoning.
- **Numbers.** Each number lives in a labelled Appendix C exhibit and is cited inline ("see Exhibit C.2").
- **Diagrams.** Mermaid (`flowchart`, `sequenceDiagram`, `stateDiagram-v2`, `erDiagram`), at most about 12 nodes each, labels in plain words, a one-sentence caption, cited in the text as "Figure N". A diagram that needs more detail is split, or moved to Appendix D.
- **From the grilling.** Settled decisions form the Recommendation; options the user rejected are the Options section's losers, with the user's reason; `assumed (auto)` decisions are named in The ask as unconfirmed.

Done when the memo ends in a specific ask, every number traces to an Appendix C exhibit, both a *today* and a *proposed* picture exist, and a reader who never heard the grilling can follow the argument.

## The appendices (all technical detail lives here)

- **A: Code changes.** Each change in **TypeScript, JavaScript and Go**, repo language first and marked "(repo)"; the implementer builds from that one, and the other two are faithful translations in each language's idiom. Each snippet compiles alone or is marked as an excerpt. Each change ends with **Example: how it works**: realistic input, output, a short trace or table, and at least one edge case. A change with no meaningful code says so in one line.
- **B: Execution plan.** The implementer's work order.
- **C: Exhibits.** Every number the narrative cites: tables, charts, measurements, the options comparison. Each is labelled, sourced, and charts have labelled axes.
- **D: Technical spec.** Only the parts this change touches: data model and schema changes, API contracts (request, response, errors), interfaces and types, migrations and backfills, config and flags, error handling, security and tenancy, performance notes, and detailed sequence or entity diagrams.
- **E: References.** Ticket, `decisions.md`, new ADRs and glossary entries, related PRs and docs.

## Template

~~~markdown
# <The decision, in plain words: "Round shift times to the nearest 15 minutes when workers clock out">

**Run:** <run-id> · **Size:** full · **Status:** Awaiting approval

> **In short:** <Two or three plain sentences: what we'll change, what it fixes, what we're asking you to approve.>

## 1. Situation
<How it works today, in plain words.>

```mermaid
flowchart LR
  A[Worker clocks out] --> B[API saves exact time] --> C[Payroll export]
```
*Figure 1: Today, the exact clock-out time flows straight into payroll.*

## 2. Complication
<What's wrong or newly needed, who it affects, why now. Cite exhibits for numbers.>

## 3. Options
<Two or three real options in prose, including the ones rejected during grilling and why. The side-by-side comparison is Exhibit C.1.>

## 4. Recommendation
<What we'll do, built from the settled decisions. What we're not doing, and why. How we'll know it works.>

```mermaid
flowchart LR
  A[Worker clocks out] --> B[Round to nearest 15 min] --> C[API saves rounded time] --> D[Payroll export]
```
*Figure 2: The proposed flow rounds the time before it's saved.*

## 5. Risks
<What could go wrong, how we'd notice, and how we'd undo it.>

## 6. The ask
<The specific approval: "Approve this plan to build X in files Y." Name any decision marked `assumed (auto)` as not yet confirmed.>

---

## Appendix A — Code changes

### A.1 <Name> — `<repo path>`
<One sentence: what this code does.>

**TypeScript (repo)**
```ts
// minimal snippet in the repo's style
```

**JavaScript**
```js
// same logic, idiomatic JS
```

**Go**
```go
// same logic, idiomatic Go
```

**Example: how it works**
```ts
roundShift({ start: "2026-11-20T08:07:00Z", end: "2026-11-20T16:52:00Z" });
// → { minutes: 525 }
```
| Input | Output | Why |
|---|---|---|

## Appendix B — Execution plan (for the implementer)

### Standards & skills in effect
- Skills: <names>; the implementer and reviewers load these
- Key rules: <the 3–7 repo rules that matter most here, with source>

### Files
| File | Change | Why | Snippet |
|------|--------|-----|---------|

### Steps
1. <ordered, concrete, each verifiable; cite snippet labels>

### Tests
- New: <file + cases, mapped to acceptance criteria and to each "how it works" example>
- Existing to keep green: <files>

### Pattern to follow
<path:line>

### Open questions
- <blocking only; otherwise the assumption you made>

## Appendix C — Exhibits
### C.1 Options compared
| | Option A | Option B | Option C |
|---|---|---|---|
### C.2 <Measurement> (source: <path / query / log>)

## Appendix D — Technical spec
<Only the parts this change touches: schema, API contracts, types, migrations, flags, errors, security/tenancy, performance, detailed diagrams.>

## Appendix E — References
- Ticket: <link> · Decisions: `.agent/runs/<id>/decisions.md` · ADRs / glossary: <paths> · Related PRs: <links>
~~~
