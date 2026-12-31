# autopilot

Hand Claude a plan, walk away, and come back to finished work and one report.

Without it, Claude tends to stop at the first "check with me" in a plan and
wait. With it, Claude settles what it can, works around what it can't, and
keeps going until every step is done or needs something only you can give.

## Install

### Claude Code

```
/plugin marketplace add statisticsVW/skills
/plugin install autopilot@skils
```

Then start a new session.

### ChatGPT desktop and Codex

```
codex plugin marketplace add statisticsVW/skills
```

That needs the Codex CLI. Then restart the ChatGPT desktop app, open the
Plugins Directory, choose **skils**,
and install Autopilot. It uses the same skill file as the Claude version, but
it hasn't been tested with OpenAI's models yet.

## Use

In Claude Code:

```
/autopilot PLAN.md
```

In ChatGPT, type `@`, pick Autopilot, and say which plan to run.

You can also call it after agreeing on a plan in chat, or hand over a
plan and say something like "don't check in with me, I'm out for the evening".
Smaller models sometimes miss the plain-English version, so type the command if
you want to be sure.

**Before you walk away:** allow the commands the plan will need. Autopilot can't
approve permission prompts for you, and it won't try to get around them.

## What to expect

| When this comes up | Autopilot |
|---|---|
| The plan leaves something undecided | Picks an option that's easy to undo and tells you why |
| The plan says to check with you, and the next step can be undone | Reviews the work itself and keeps going |
| The plan says to check with you before something permanent | Leaves that action for you and does the rest |
| Something is missing that only a person can supply | Builds everything around it and leaves you one action to finish. No made-up data |
| A step fails | Finds the cause and tries another way, without loosening the tests |

It won't deploy, publish, message people, spend money, change access, rewrite
shared history or delete files nobody can regenerate, unless the plan or your
own message names that action. "Finish everything" doesn't count as naming it.

At the end you get the result and how it was checked, the decisions it made for
you, and anything it left for you along with how to finish it.

## Good to know

- **The plan is the permission slip.** If it plainly says "delete `data/old/`",
  autopilot will. Read the plan for steps like that before handing it over.
- **It's instructions, not a sandbox.** Your permission settings are what
  actually stop a command from running.
- It has been tested on small sample plans, not on long real-world projects.
