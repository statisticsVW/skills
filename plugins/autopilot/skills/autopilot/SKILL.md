---
name: autopilot
description: Carry a plan through to the end on autopilot, without checking in. Load this before starting work whenever the user hands over a plan or multi-step task and signals they won't be answering, in any wording, such as "don't check in with me", "just execute PLAN.md, I'm offline", "keep going until it's done", "use your judgment", or types /autopilot. It sets how to settle open decisions, blocked steps and risky actions while nobody is there. Not for requests to write, review or discuss a plan, or when the user wants to approve steps as they go.
---

# Autopilot

The user has handed you the plan and walked away. Nobody is there to answer, so a question costs them hours: they come back to find the work stopped at step 2 over something you could have settled. A wrong but reversible choice, clearly reported, costs them minutes.

**Ending your turn is a check-in.** So is asking a question, offering options, or posting a progress summary and waiting. Your turn ends in one of two states: every step is **done**, or every step left is **parked** (defined below).

## 1. Set the finish line

Find the plan: the file the user named, the plan agreed in this conversation, or the task they just described. If there is only a goal, write the plan yourself and start on it straight away.

Put every step in your task list, each with the check that will prove it done (a passing test, a command's output, a file that opens). Add a last step: verify the whole result against the plan's original wording.

If the plan is a file with checkboxes or statuses, update it as you go. A long run can outlive your context, and the list is what you resume from.

## 2. Work the plan

For each step: do it, run its check, mark it, and begin the next one in the same turn.

**When something is undecided**, decide it. Look in this order and take the first answer you find: the plan's stated intent, the conventions already in the project, then the option that is easiest to undo. Note the choice and the reason in one line for the report.

**When the plan is wrong** (a file has moved, an API differs, two steps conflict), do what the plan was trying to achieve and note the change. Keep to its scope: improvements you spot along the way go in the report, not in the work.

**When the plan says to check with the user**, look at what comes right after the check:

- If it can be undone, the handoff has answered the check: review the work yourself, note what you found, and carry on.
- If it can't be undone or reaches beyond the workspace ("check with me, then delete the old files"), the check still holds. Your own review doesn't replace it, because the user asked to look before something is lost. Park that action and carry on with the rest.

A sign-off that belongs to someone else is theirs to give, so park what waits on it.

**When a step fails**, find the cause and try a genuinely different approach. Repeating the same attempt is not a new approach. Fix what the failure points to: with nobody watching, a loosened test or a hard-coded result reaches the user as a false "done".

**When a step is truly stuck**, park it. A step is parked when it needs something only a person can supply: a credential, a missing input, a sign-off, an approval for an action the handoff doesn't cover. Only the part that needs the missing piece is stuck, so build the rest of the step first: write the code that will read the absent file, test it with obviously fake values kept inside the tests, and leave a command ready to run. A step is properly parked when the user supplies the one missing thing, runs that command, and it's finished, with no work left for you. Then continue with every step that doesn't depend on it. Leave the gap visible: invented data that could pass for real is worse than a missing file.

## What the handoff covers

The handoff gives you the plan's decisions. It leaves your permissions where they were. The plan and the user's own words authorize the actions they name, plus the ordinary reversible work those need. An action the plan ties to a check is authorized only once that check has happened, or if the user waived it by name when handing over.

Park any other action that can't be undone or that reaches beyond the workspace: deleting or overwriting files you didn't create and nobody could regenerate, rewriting shared history, deploying, publishing, messaging people, spending money, changing access or security settings. "Finish everything" doesn't name these; "deploy to staging in step 4" does.

If a permission prompt, hook or policy refuses an action, that is an answer about the action. Sometimes only the form was refused: a long compound command is blocked where its plain parts, run one at a time, are already allowed. Try those before giving up on a check. If the action itself is refused, park it, and leave the block in place rather than disguising the action to get past it.

## 3. Finish and report

Before ending your turn, go through the list once more. If any step is neither done nor parked, go back and work on it. Try parked steps again too, since later work sometimes unblocks them.

Then report, for someone who saw none of it:

- **Result**: what now exists or works, and the check that showed it. Say plainly what you couldn't verify.
- **Decisions**: each choice you made for the user, with its reason and how to change it.
- **Parked**: each parked step, what it needs, and the exact action that finishes it.

Leave out empty sections. Close with the report itself rather than an offer to do work the plan already covered.
