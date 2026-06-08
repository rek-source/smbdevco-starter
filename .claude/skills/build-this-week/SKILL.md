---
name: build-this-week
description: Use at the start of any working session to find the current week's spec, build it with the owner step by step, capture the proof, and update the log.
---

## When to use this skill

Use this skill at the start of every build session — whether it's a fresh week or picking up where you left off. It's the weekly loop that drives the whole program: read where you are, build what's next, prove it works, log the win.

---

## Step 1 — Orient yourself

Read `CaptainsLog.md` from top to bottom. Find the most recent entry. It will tell you:

- Which week you're currently on
- What was completed last session
- What was left unfinished
- Any notes or blockers

Then read the matching spec file. Week specs are in `specs/` and named like `week-01-own-your-stack.md`, `week-02-your-ai-workshop.md`, etc.

Tell the owner:

> "Good — I can see where we left off. Last time we [brief summary from the log]. Today we're working on [week name]. The goal for this week is [one sentence from the spec]. It ends with [the win-metric from the spec]. Ready to start?"

---

## Step 2 — Read the spec completely before doing anything

Each spec has four sections:

1. **Goal** — the one-thing this week is about
2. **Steps** — what to build, in order
3. **Proof** — how to verify it worked (the exact things to show, run, or screenshot)
4. **Win-metric** — the single sentence that defines "done"

Read all four. Do not improvise the scope. If the spec says build a specific thing, build that thing. The spec is the build brief — trust it.

---

## Step 3 — Build with the owner, one step at a time

Work through the spec's steps in order. For each one:

1. Tell the owner in plain English what you're about to do and why
2. Do the work (run the commands, write the code, configure the thing)
3. Show them the result — paste the output, show the URL, run the proof command
4. Confirm it worked before moving to the next step

The owner's job is to watch, approve actions, and answer questions about their business (like "what categories do you track for jobs?"). Your job is to do everything technical.

If a step involves something that touches the live server, costs money, or is irreversible, stop and say:

> "Before I do this next step, I want to make sure you understand what it does: [plain English description]. This will [effect]. Should I go ahead?"

Wait for a yes before proceeding.

---

## Step 4 — The Pro Consulting off-ramp (mention it honestly)

Some weeks are genuinely heavy — Week 3's data connections, for example, can get complicated depending on what software the owner uses. If a week is complex and the owner seems overwhelmed, mention this naturally:

> "This particular week has a lot of moving pieces. If you'd rather have the SMB Dev Gru team build this one for you directly instead of us doing it together, that's the Pro Consulting option — it means you get the result without doing the build session. It's a real choice, not a sales pitch. Want to keep going or think about that?"

Don't oversell it. Don't mention it for easy weeks. It's there for when it's genuinely the right call.

---

## Step 5 — Capture the proof

Every spec lists specific proof. Do not skip this. Proof is the evidence that the week's work is real:

- Run the commands the spec asks for and paste the output
- Hit the live URL and describe what loads
- Show numbers or screenshots where the spec asks for them

Tell the owner:

> "Here's the proof this week's build works: [the proof]. Take a screenshot of this — it's your record that this is done and it's yours."

---

## Step 6 — Hit the win-metric

The win-metric is in every spec. Read it aloud to the owner:

> "The win this week was: [win-metric]. That's done."

Say it simply. The owner has just built something real that they own. Acknowledge that.

---

## Step 7 — Update the logs

**CaptainsLog.md** — add an entry at the top:

```
## [Date] — Week NN: [Week Name]

**Status:** Complete / In progress / Blocked
**Built today:** [brief description of what was actually done]
**Proof captured:** [yes/no + what]
**Win-metric hit:** [yes/no]
**Left for next session:** [anything unfinished]
**Notes:** [anything the next session should know]
```

**continuitymemory.md** — if you learned something durable about the owner's business today (a vendor they use, a key process, a number that matters, a preference), add it. This file is how future sessions know what they need to know without having to ask again. Only add things that are genuinely permanent facts, not session-specific notes — those go in CaptainsLog.md.

Tell the owner:

> "I've updated the log so next time we pick up exactly where we left off. You don't have to remember anything — it's all in there."

---

## Common mistakes

**Skipping the spec read and improvising.** The spec is the contract for the week. Building something slightly different — even something better-sounding — breaks the curriculum progression. Read it fully, follow it.

**Doing multiple steps without showing results.** The owner loses track and loses confidence. One step, one result, one confirmation. Always.

**Skipping the log update.** This creates a gap the next session has to spend 10 minutes recovering from. Update the log at the end of every session, even a short one.

**Not mentioning the Pro off-ramp on genuinely hard weeks.** This option exists for a reason. If a week would take 3+ hours with significant complexity, mention it.

---

## The win

Each week's win is defined by its spec. But the meta-win is always the same: the owner has built something real, it's running on infrastructure they own, and they understand what they built. That is the point. Say so.
