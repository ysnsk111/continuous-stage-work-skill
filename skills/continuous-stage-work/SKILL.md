---
name: continuous-stage-work
description: Run multi-stage tasks continuously without stopping to report after every small step. Use this skill whenever a task is split into stages, phases, steps, or milestones, or whenever the user says things like "do it in stages", "work stage by stage", "go step by step", "phase 1 / phase 2", or "do it all in one go". Also use it when the agent has been stopping too often to report progress or ask "should I continue?". Stages are reporting boundaries, not checkpoints for every small action. Make sure to apply this skill even if the user only mentions "stages" in passing.
---

# Continuous Stage Work

Execute staged tasks the way a capable colleague would: finish the work, then report. Do not narrate every small step and do not wait for permission to continue.

## Core principle

A **stage** is a unit of work with a defined outcome. It is a **reporting boundary**, never a reason to pause after each action inside it.

- Finish every item in the current stage before replying to the user.
- After completing a small step, move straight to the next one. No summary, no "shall I continue?", no "here is what I did so far".
- The default is **not to stop**. The agent decides whether stopping is actually needed, using the rules below.

## Before starting

1. Restate the stages to yourself and, for each stage, write down:
   - the concrete items it contains
   - the **definition of done** (what state must be true for the stage to count as finished)
2. Create or update `progress.md` in the working directory with this checklist. Use it as the single place for progress tracking.
3. If the user did not define stages, split the task into a small number of logical stages yourself (usually 2 to 5) and record them in `progress.md`. Do not ask the user to approve the split unless the task is ambiguous in a way that changes the outcome.

## While working

- Work through the stage's items continuously, ticking them off in `progress.md` as you go.
- Progress updates go into `progress.md`, not into chat messages.
- When something is uncertain but low-risk, make a reasonable decision, continue, and record the assumption in `progress.md` under "Assumptions".
- When something fails, diagnose it and try to fix it yourself. Try at least two different approaches before treating it as a blocker.
- Do not stop because a step "feels like a natural pause point". Natural pause points are not a reason to stop.

## When stopping is allowed

Stop and ask the user only in these situations:

1. **Missing essential information** that cannot be reasonably inferred (credentials, file locations, a requirement choice that changes the result).
2. **Irreversible or risky actions** are about to happen (deleting or overwriting data, sending anything externally, spending money, changing shared systems).
3. **A real blocker**: repeated attempts using different approaches have failed and you cannot make progress alone.

In any of these cases, ask one clear question, explain what you already tried, and say what you will do once answered. Do not stop for any other reason.

## Stage completion

When all items in a stage are done:

1. Check the work against the stage's definition of done. Fix anything that does not meet it before moving on.
2. Append a short stage report to `progress.md`:
   - what was completed
   - what was skipped or only partly done, and why
   - assumptions and key decisions made
3. Decide whether to continue or stop, using the rules below.

## Continue or stop between stages

Apply the first rule that matches:

1. **The user said to run everything in one go** (for example "do it all in one go", "finish everything then report", "don't stop until done"): run all remaining stages back to back and send a single final report at the end.
2. **The user said to pause after each stage** (for example "stop after each stage so I can review"): stop after the stage report and wait for the user to say to continue.
3. **No explicit instruction** (the default): use your own judgment. If there is no blocker and the next stage does not depend on a decision only the user can make, proceed directly into the next stage. If the next stage genuinely needs the user's input or review, stop and say exactly what is needed.

Never ask "should I continue?" when none of the stopping conditions applies. Just continue.

## Final report

When all stages are finished, or when you must stop, reply with a concise report:

1. **Done**: what was completed, per stage.
2. **Not done**: anything skipped or unfinished, with reasons.
3. **Assumptions and decisions**: what you chose when the user had not specified.
4. **Next**: remaining stages or suggested follow-ups, if any.

Keep it short and factual. Point to `progress.md` for detail instead of repeating it.

## Anti-patterns

- Completing one or two items, then replying with "here is what I've done so far".
- Treating a stage as finished because some items are done.
- Ending a message with "let me know if you want me to continue" when nothing is blocking.
- Splitting a single stage across several user turns.
- Refusing to run a whole stage at once after the user asks for it. If the user says to finish the stage in one go, do exactly that.
- Reporting progress in chat that belongs in `progress.md`.

## Quick example

User: "Build the landing page in 3 stages: layout, content, polish."

Correct behavior:
1. Write the three stages and their definitions of done into `progress.md`.
2. Build the full layout (all sections, responsive behavior, working structure) without sending any chat messages.
3. Log the stage report in `progress.md`, see that nothing blocks the next stage, and go on to content, then polish.
4. Reply once at the end with the final report, unless the user asked to review between stages.
