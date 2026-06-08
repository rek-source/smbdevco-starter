# Week 14 — Payroll Automation: From Hours to Paychecks Without the Spreadsheet Slog

**Evergreen system (Systems Library)**
**The win (by end of week):** Hours are captured at clock-in for at least one crew, overtime and per-job totals compute automatically, and you produce a clean payroll-ready export. Measure: a pay period processed without retyping a single timesheet.
**What this is (plain):** Payroll Automation means hours get recorded the moment they happen — clock in, clock out — and the math (regular, overtime, by job) is done for you, so payday is a quick review instead of a night of typing.
**Why it matters (the pain):** Every pay period you become a data-entry clerk: squinting at handwritten timesheets, retyping hours into a spreadsheet, hand-calculating overtime, and praying you didn't fat-finger a number that under- or over-pays a real person. It eats an evening and one mistake costs you trust.

---

## What we're building

Payroll is where small errors get expensive and personal — underpay someone and you've broken trust; overpay and you've lost money you won't get back. Most small businesses run it on handwritten timesheets retyped by hand under deadline pressure, which is exactly how errors happen.

This system doesn't replace your payroll provider or your accountant. It cleans up the messy front half — capturing hours accurately and doing the math — so what reaches payday is already correct.

Capture quality by method:

| Capture method | Quality |
|---|---|
| App/kiosk clock-in/out | Best — timestamped, no recall error |
| Clock-in tied to job start | Best for job costing — hours attach to the job automatically |
| Daily entry by the worker | Good |
| End-of-week recall | Poor — guessed, rounded, error-prone |
| Manager retyping paper later | Worst — two chances to err |

Move capture as close to the moment as you can. Everything downstream gets easier.

Once hours are clean, these calculations run automatically — not by hand:

- **Regular vs. overtime** — applying your state's actual rule (e.g. over 40/week, or in California over 8/day).
- **By job / cost code** — so you know labor cost per job, not just per person.
- **PTO and unpaid time** — tracked, not guessed.
- **Totals per worker per period** — the number your payroll provider actually needs.

The output is one clean export your payroll provider ingests — Gusto, ADP, QuickBooks Payroll, whoever cuts the checks. You're feeding them correct numbers instead of a shoebox. The shoebox is where the errors lived.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **Pick your capture method and switch one crew to it** — Owner decides, agent sets up. Choose app or kiosk clock-in (tied to jobs if possible) and roll it out to one crew so hours are recorded when they happen, not reconstructed on Friday. If you're on Gusto, QuickBooks Time, Jobber, or Housecall Pro, the built-in time tracking is the right starting point — the agent turns it on and connects it to your job records. If you're going native, the agent builds the clock-in form (phone-friendly web form or kiosk) and the `time_entries` table. **Proof required: one complete clock-in and clock-out by a real crew member, with the timestamp visible in the system.**

2. **Encode your state's overtime rule** — Owner confirms the rule, agent encodes it. Look up your exact overtime rule (federal is over-40/week; California is over-8/day AND over-40/week; other states vary). Write it down explicitly — the agent does not guess at employment law. The agent then configures the OT calculation to apply that exact rule automatically. **Important:** if you're unsure of your state's rule, stop here and confirm it with your accountant or HR advisor before encoding anything. *(No proof required — agent confirms the rule is saved and shows you a sample calculation.)*

3. **Compute regular, overtime, and per-job totals** — Agent runs, owner checks the math. The agent runs a full pay period (or the current partial period if you just switched) through the system and produces a breakdown: regular hours per worker, overtime hours per worker (flagged separately), and labor hours per job. The owner spot-checks two or three workers against their own recollection. *(No proof required — owner confirms the numbers look right.)*

4. **Produce a clean export and reconcile against a manual count** — Agent exports, owner verifies. The agent generates the payroll-ready file in the format your provider accepts (CSV, XLSX, or direct integration). Owner takes one worker and manually adds up the hours from their clock-in records to verify the export total matches. If it ties, the system is ready. **Proof required: the exported file and a note confirming the spot-check reconciliation tied out.**

---

## How it fits their stack

- **If they already use a tool (BYO):** Gusto, QuickBooks Time, Jobber, and Housecall Pro have time tracking and OT math built in. The agent switches the crew to app clock-in tied to jobs and verifies the existing payroll export — so nobody retypes anything. The agent connects read-only to pull the time data using the `connect-a-data-source` skill if you want it visible on your dashboard.
- **If they're going native (own Postgres):** The agent builds a `time_entries` table (worker, job, clock_in, clock_out) fed by a kiosk or phone clock-in form. A job computes regular/OT per your state rule and per-job totals, and exports the CSV your provider imports. The hours data stays yours — owned, portable, auditable.

---

## The AI superpower

With clean time data in your own stack, the agent becomes a payroll auditor that never gets tired:

- "Flag any timecard this period that looks off — missing clock-outs, impossible overlaps, hours far above this person's norm."
- "Which jobs ran over their estimated labor hours, and by how much?"
- Draft a plain-English summary of the period's labor cost by job for your weekly review.

The AI checks and explains. It never writes the paycheck. The deterministic math and your provider do that — the AI just keeps the inputs honest.

---

## Safety rails for this system

**Payroll touches real people's income. Extra care and explicit confirmation apply at every step.**

- **The agent never auto-pays anyone.** Producing a payroll export is as far as the agent goes. The owner reviews the export, approves it, and submits it to the payroll provider. No automated submission, ever.
- **No payroll action without a confirmed backup.** Before any schema change to the `time_entries` table, the agent takes a `pg_dump`. Payroll records are the last thing you want to lose.
- **Overtime rules are owner-confirmed, not agent-assumed.** The agent will not encode an OT rule without the owner stating it explicitly. Employment law is your accountant's domain; the agent's job is to apply the rule you confirm, not interpret it.
- **Exports are reviewed before submission.** The owner reads the export file before it goes to Gusto/ADP/QuickBooks Payroll. The agent flags any worker whose total looks unusual (more than 20% above their own norm) and asks you to verify before you submit.
- **Never expose time records to the public internet.** The `time_entries` data lives in Postgres on your server, bound to localhost. It is not served to any external API without your explicit approval.
- **Data stays in your Postgres.** Time records do not sync to a third-party analytics service without your explicit approval and a read-only key.
- **Test the export format against your provider's spec before a live pay period.** Upload a test file to your payroll provider's sandbox (if available) and confirm it parses correctly before using it on a real period.

---

## Don't want to build it yourself?

Pro Consulting sets up clock-in capture, encodes your state's overtime rules, and builds the export your payroll provider accepts, hosted on your server. You own the time records and the job-cost history.
