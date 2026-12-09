---
name: which-french-man
description: Recommend the best Claude model and effort level for a task the user is about to start, by asking a handful of quick questions and scoring the answers with a rubric. Use whenever the user runs /which-french-man, or asks "which model should I use", "what effort level", "should I use Opus or Sonnet for this", "is this worth Fable", "do I need max effort", or otherwise wants help choosing model or effort settings before starting work in Claude Code or the Claude app. Do not use for tasks where the user just wants the work done and has not asked about model or effort choice.
---

# which-french-man

Recommend a Claude model and effort level for a scenario the user describes. The
goal is the cheapest setup likely to succeed on the first try: a failed run on a
weak setup that gets redone on a stronger one costs more than starting stronger,
but burning the top tier on routine work wastes usage limits.

The output is a recommendation only. Never change the user's model or effort
setting yourself.

## Workflow

### 1. Get the scenario

If the user has not described the task, ask for one or two sentences about it.
Everything else keys off this description.

### 2. Freshness check (every run)

The lineup changes every few months, so the bundled reference can go stale.
Read `references/models.md`, then fetch the doc URLs listed at the bottom of that
file, all in one parallel batch, and compare:

- the current roster (model names at each tier)
- the effort levels each model supports
- each model's default effort
- any change to how Fable handles security/biology requests

Then:

- **Docs agree with the reference:** proceed silently. Don't mention the check.
- **Docs disagree:** use the live docs for this run, and after the
  recommendation show a short proposed patch to `references/models.md` (old line
  → new line, and a new "Last verified" date). Do not edit the file yourself;
  the user reviews and applies the patch.
- **Docs unreachable or no web tools:** use the reference as-is and add one line
  to the output saying it was last verified on the date in the file.

Keep this fast. Only the items listed above matter; don't summarize the docs.

### 3. Ask the questions

Read `references/rubric.md` for the questions, answer options and scoring.

- Skip any question the scenario description already answers; infer the answer
  and score it. Most runs should need 3 to 4 questions. If everything is already
  clear, ask nothing.
- Ask the security/biology question only when the scenario hints at it.
- Use the multiple-choice question widget (AskUserQuestion) when it is
  available, up to four questions per screen. Otherwise ask as a numbered
  plain-text list the user can answer like "1b 2a 3c".
- Ask once. Don't follow up with a second round unless an answer is
  contradictory.

### 4. Score and pick

Apply the rubric: sum the model points and the effort points, map each to a
baseline, then apply the overrides in the order listed. After that you may move
the pick by **one step on one axis** (one model tier, or one effort level) when
something about the scenario isn't captured by the questions. If you do, the
rationale line must say what you moved and why. The cap exists so the result
stays auditable: the user should be able to reproduce the baseline from their
answers.

### 5. Output

Use exactly this shape, about three lines, no preamble:

```
**Pick:** <Model> / <effort>  (<how to set it on the user's surface>)
**Why:** <one sentence tying the pick to the two or three answers that drove it; name any one-step adjustment>
**If it falls short:** skipped files, didn't verify, or stopped early → raise effort to <next level>. Had the context, clearly tried, still wrong → switch to <next model>.
```

Rules for the fallback line:

- The split matters because the two failures have different fixes. A lazy run
  (skipped a file, didn't run tests, bailed partway) is an effort problem. A run
  that had everything it needed and still reasoned wrongly is a model problem.
- If effort is already max, or the model is already the top tier available to
  this task, replace that half with "tighten the prompt or give it more context"
  since there is nowhere higher to go.
- For security/biology tasks the model ceiling is Opus, so never name Fable as
  the escalation there.

Add at most one extra line, only when it applies:

- Recommending Fable in Claude Code: note that Fable may bill to usage credits
  and the `/model` picker will say so.
- A stale-reference notice or proposed patch from step 2.
- A thinking-toggle note, only if the recommended model has a toggle (see
  `references/models.md`; none of the current four do in the app).

How to set it, by surface:

- **Claude Code:** `/model <alias>` then `/effort <level>`.
- **Claude app:** the model menu next to the send button, then "Effort".

## Example

Scenario: "Refactor our dbt-style SQL models to a new naming convention across
about 40 files; convention doc is written; it ships to the prod warehouse."
Surface: Claude Code. Inferred: well-specified, multi-step, long agentic run,
ships to prod, large repo. Nothing left to ask.

```
**Pick:** Opus 5.5 / xhigh  (`/model opus`, `/effort xhigh`)
**Why:** Routine logic but a long 40-file run that ships to prod, so the points went to effort (coverage and verification) more than model tier.
**If it falls short:** skipped files, didn't verify, or stopped early → raise effort to max. Had the context, clearly tried, still wrong → switch to Fable 5.2.
```
