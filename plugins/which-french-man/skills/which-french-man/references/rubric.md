# Rubric

Default weights, v1. They are a starting point meant to be tuned: if picks feel
consistently too high or too low, change the thresholds first, then the points.

Each answer adds **M** points (model tier) and **E** points (effort).

## Questions

**Q1. Surface** (no points; decides how-to-set wording)
- a. Claude Code
- b. Claude app (web, desktop, mobile)

**Q2. Ambiguity: how well-specified is the task?**
- a. Fully specified, I could hand it to a junior with no questions (M0, E0)
- b. Mostly clear, a few gaps to fill (M1, E0)
- c. "Figure out what I mean", open-ended or underspecified (M2, E1)

**Q3. Reasoning depth: how hard is the thinking?**
- a. Lookup, transform, mechanical edit, question about material in view (M0, E0)
- b. Multi-step logic, ordinary debugging, analysis, design within known patterns (M2, E0)
- c. Hard or novel: subtle bug, architecture decision, unfamiliar domain, tricky stats or DAX (M4, E1)

**Q4. Run length and autonomy**
- a. One-shot answer (M0, E0)
- b. Short back-and-forth, I'm steering (M0, E0)
- c. Long agentic run across many files or tools, mostly unattended (M1, E2)

**Q5. Cost of being wrong**
- a. Throwaway, I'll eyeball it (M0, E0)
- b. Rework would be annoying (M0, E1)
- c. Ships to prod, a stakeholder, or is hard to undo (M1, E2)

**Q6. Context size**
- a. A snippet or short prompt (M0, E0)
- b. A few files or a document (M0, E0)
- c. A large repo or long documents (M1, E1)

**Q7. Security or biology?** (ask only if the scenario hints at it; no points)
- a. No
- b. Yes, it touches cybersecurity (exploits, malware, vuln analysis) or biology

## Baseline mapping

Model score M ranges 0 to 9:

| M | Model |
|---|---|
| 0–1 | Haiku |
| 2–3 | Sonnet |
| 4–6 | Opus |
| 7–9 | Fable |

Effort score E ranges 0 to 7:

| E | Effort |
|---|---|
| 0 | low |
| 1–2 | medium |
| 3–4 | high |
| 5–6 | xhigh |
| 7 | max |

Use the current model name for each tier from `models.md` (or the live docs).

## Overrides (apply in this order)

1. **Haiku needs a tight spec.** If the baseline is Haiku and Q2 is b or c, use
   Sonnet. Smaller models do best with precise, step-by-step instructions.
2. **Security/biology caps at Opus.** If Q7 is b and the baseline is Fable, use
   Opus and raise effort one level (max stays max). Fable's safeguards in these
   domains reroute flagged requests to older, weaker models, so asking for Fable
   can get you less than Opus.
3. **Unsupported effort.** If the chosen model doesn't support the chosen level
   (check `models.md`), use the highest supported level at or below it.

## Judgment adjustment

After overrides, the pick may move one step on one axis, with the reason stated
in the output. Typical reasons:

- The user says the last attempt at this same task failed on a given setup:
  move up from that setup along the axis that matches the failure.
- The user signals they are tight on usage limits: move down one step on
  whichever axis the scores cleared by the smallest margin.
- A larger model has been doing routine work in a long session: suggest
  dropping a tier for speed.
- In Claude Code, Opus was picked mainly for planning ambiguity but the
  execution is mechanical: mention `opusplan` (Opus plans, Sonnet executes) as
  the alternative instead of moving a step.

Never move both axes, and never move more than one step.

## Escalation order (for the fallback line)

- Model: Haiku → Sonnet → Opus → Fable (Opus is the ceiling when Q7 is b)
- Effort: low → medium → high → xhigh → max

## Worked checks

| Scenario | Answers | M | E | Pick |
|---|---|---|---|---|
| Rename a column in one SQL snippet | 2a 3a 4a 5a 6a | 0 | 0 | Haiku / low |
| Debug a DAX measure, a few files, annoying if wrong | 2b 3b 4b 5b 6b | 3 | 1 | Sonnet / medium |
| 40-file refactor to a written convention, ships to prod | 2a 3b 4c 5c 6c | 5 | 5 | Opus / xhigh |
| Design a new pipeline architecture from a vague brief | 2c 3c 4b 5b 6b | 6 | 3 | Opus / high |
| Vague, novel, long unattended run, prod, big repo | 2c 3c 4c 5c 6c | 9 | 7 | Fable / max |
| Same as above but security review | + 7b | 9 | 7 | Opus / max |
