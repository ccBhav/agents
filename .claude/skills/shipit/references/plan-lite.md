# Lite plan

For a small, low-risk change: at most 3 files, no schema, public API, auth, payments, money or time-math change. One short plain-language paragraph (everyday words, short sentences, the glossary's terms), a small Mermaid diagram when the change alters a flow, then the appendices. Snippets are in the repo's language only; technical detail stays in the appendices.

When the work turns out bigger or riskier than that, say so in the paragraph and recommend re-planning as `full`.

~~~markdown
# <Title as a decision>

**Run:** <run-id> · **Size:** lite · **Status:** Awaiting approval

<Two to four plain sentences: what changes, why, and the one risk worth knowing.>

<Optional: a Mermaid diagram (≤ 8 nodes) when the flow changes, with a one-line caption.>

## Appendix A — Code changes
### A.1 <Name> — `<path>`
```<repo language>
// snippet
```
**Example: how it works**: input → output, plus one edge case.

## Appendix B — Execution plan
### Standards & skills in effect
### Files
| File | Change | Why | Snippet |
|------|--------|-----|---------|
### Steps
### Tests
### Pattern to follow
### Open questions
~~~
