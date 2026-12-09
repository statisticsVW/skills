# Models and effort reference

**Last verified:** 2026-12-08 (against the doc URLs at the bottom)

## Roster

| Tier | Model | Claude Code alias | API ID | Relative cost | Positioning |
|---|---|---|---|---|---|
| 1 | Haiku 5.5 | `haiku` | `claude-haiku-5-5` | $ | Fast, high-volume, simple and well-specified tasks |
| 2 | Sonnet 5.5 | `sonnet` | `claude-sonnet-5-5` | $$ | Daily driver; best mix of speed and intelligence |
| 3 | Opus 5.5 | `opus` | `claude-opus-5-5` | $$$ | Complex reasoning, long agentic coding and knowledge work |
| 4 | Fable 5.2 | `fable` | `claude-fable-5-2` | $$$$ | Hardest reasoning and long-horizon agentic work |

Relative cost is per token, each tier roughly 2x the one below from Sonnet up;
Haiku is far cheaper than Sonnet. Effort multiplies on top: higher effort means
more thinking, more files read, more tool calls and more verification, so more
tokens. On hard multi-step work a bigger model can cost less in total because it
needs fewer attempts.

Not in the roster: Mythos 5.2 (limited access; the user does not have it).

## Effort levels

All four models support: `low`, `medium`, `high`, `xhigh`, `max`.

| Level | Use for |
|---|---|
| low | Routine tasks; stretches usage furthest. Claude asks for context rather than digging for it |
| medium | Routine tasks with a little more care |
| high | Best overall balance of quality and speed |
| xhigh | Long-running coding and agentic tasks; deeper than high, cheaper than max |
| max | Deepest reasoning and most thorough analysis |

Effort is not just thinking time. It sets how much total work Claude does per
turn: thinking, files read, tool calls, verification, and how far it pushes
before checking in.

## Defaults

- **Claude Code:** `medium` for Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5.
  Default model is Opus 5.5 on Pro, Max, Team and Enterprise. Fable is never a
  default; it must be selected.
- **Claude app:** each model's recommended level is marked "Default" in the
  Effort menu. If the user asks what the default is, point them at that marker.
- **API docs** list default effort as high for Fable 5.2 and Sonnet 5.5, medium
  for Opus 5.5 and Haiku 5.5.

## Thinking

- Thinking cannot be turned off in the app for any of the four roster models.
  On Fable 5.2 and Opus 5.5 it is always on at every effort level. To make
  these models think less, lower the effort level.
- So there is no thinking toggle to recommend for the current roster. Older
  models (Opus 4.7, Opus 4.6, Sonnet 4.6) still have one.

## Fable caveats

- **Security and biology:** Fable requests flagged by safety classifiers (most
  often cybersecurity or biology) are automatically re-run on older models:
  cybersecurity flags on Opus 4.8, biology flags on Opus 5. Route these tasks
  to Opus 5.5 instead. (Opus 5.5 biology flags can also re-run on Opus 5; say
  so if the task is biology.)
- **Billing in Claude Code:** Fable usage can bill to usage credits; the
  `/model` picker shows "Requires usage credits" when that applies.

## How to set

- **Claude Code:** `/model <alias>` (or `/model` for the picker); `/effort
  <level>` (or `/effort` for a slider). `opusplan` uses Opus in plan mode and
  Sonnet for execution.
- **Claude app:** model menu next to the send button → pick model → "Effort" →
  pick level. Changes apply from the next response.

## Doc URLs for the freshness check

- https://code.claude.com/docs/en/model-config.md (aliases, effort levels and defaults, Fable notes)
- https://platform.claude.com/docs/en/about-claude/models/overview (current roster)
- https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings (app effort and thinking)
- https://www.claude.com/blog/claude-model-and-effort-level-in-claude-code (guidance on model vs effort)
