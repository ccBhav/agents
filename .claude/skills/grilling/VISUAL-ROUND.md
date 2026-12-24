# Asking a round on a page

One private page per grilling session, reused for every round. `page/index.html` is the finished template: it draws the questions, saves the choices and never needs editing. You write only `round.js`.

## Make it

1. Copy `page/index.html` to a new folder that `publish_files` can read (the scratchpad, or the run folder), replacing `__TITLE__` with a two-to-four-word page name.
2. Write `round.js` beside it. When both files sit inside a linted repo, save it as `round.js.txt` and publish it as `round.js`:

```js
const ROUND = {
  id: "r1",                        // r2, r3 for later rounds
  title: "Decisions on …",
  lead: "What this is about, and what the answers change.",
  settled: ["Earlier decision: answer"],         // from round 2 on
  hero: { html: "…", run(root) {} },             // optional: the rule all the questions share, with sliders to try it
  questions: [{
    id: "q1",                      // never reused, across all rounds
    title: "The question?",
    body: ["Only the facts needed to choose."],
    recommended: "a",
    why: "One or two sentences, with the cost.",
    options: [{ id: "a", title: "…", text: "What happens, and what it costs.", svg: fig("same claim in words", "…") }],
  }],
};
```

3. Check it once in a headless browser: no script errors, no text cut off or overlapping, readable at 400px wide.
4. Publish both files with `publish_files`, then `declare_capabilities` with `{"db":{"rules":[{"path":"answers","read":"view","write":"admin"},{"path":"rounds","read":"view","write":"admin"}]}}`. For a later round, publish both files again to the same slug; saved answers stay.

## Draw the consequence

The picture is the question. Each option gets its own picture of **what happens if it is chosen**, and every option of a question shows the same scene, so the eye finds the one thing that differs.

- Draw the real case: actual names, distances, times and messages. A box with the option's name in it is a restated title.
- Match the picture to the decision: places or limits → zones to scale; order or timing → a timeline; a list being processed → rows with a tick or a cross; wording or UI → the screen with the real words; data or services → boxes and labelled arrows; amounts → bars.
- Green is what works, red is what is lost or refused, grey is what was already there. Say it in a word too.
- The recommended option shows its cost as plainly as the others.
- Helpers in the template: `fig(label, body, w=320, h=190)`, `txt`, `zone`, `box`, `line`, `arrow`, `yes`, `no`, `person`. All options of one question use the same size.

## Ask, then read the answers

In chat, give the link and one line per question with its recommendation, so the round can also be answered there. Ask the user to say when they're done.

Then read `answers` with `db_list`. A `note` outranks the `choice` beside it. A question with neither is still open: ask it again. Repeat the answers back in one short list before acting on them.

With no artifacts server, open the same files locally: the page then offers **Copy my answers**. With no browser either, ask in text.
