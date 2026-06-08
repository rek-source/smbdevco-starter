# Week 5 — Ops Command Center: One Glance Replaces Five Texts

**Hub:** dashboard
**The win (by end of week):** Your pipeline-by-status panel is live with dollar values — one glance replaces five texts.
**What this is (plain):** An Ops Command Center is one screen on the dashboard you already own that shows every job or order, what status it's in, how much money it's worth, what's gone stale, and what's happening this week. It's the operations view of your business that updates itself, so you stop carrying it all in your head.
**Why it matters (the pain):** Every Monday morning you text five people the same question — "where are we on the Henderson job?", "did the Garcia order ship?", "is Valley Plumbing invoiced yet?" — and you spend an hour stitching the answers together before you can actually run your day.

---

## What we're building

In Phase 1 you stood up a stack you own — your domain, your server, your dashboard shell. In Week 4 you wired the first reporting view: the Finance Command Center, where money lives. Week 5 wires the second view: operations — where the *work* lives.

Finance tells you what you've collected. Operations tells you what's in flight and where it's stuck. Once this panel is live:

- You start Monday already knowing every open job, its status, and its dollar value
- Work that's gone quiet surfaces itself instead of dying silently in someone's inbox
- You answer "where are we on X?" by glancing at a screen instead of texting five people
- The `ops-analyst` agent has a clean operational picture to reason over

Whether the data comes from Jobber, Monday, your CRM, or a table in your own Postgres, the aggregation layer and the view are yours.

**The three panels you're building:**

**Panel 1 — Pipeline by status (with dollar value).** Every open job or order, grouped by its status, with the dollar total for each status. Not a count — a dollar figure. "14 open jobs" is trivia. "$127,000 in open work, $48K of it still in Estimate" is a decision.

**Panel 2 — Overdue / stale-work alerts.** The jobs that have been sitting in one status too long. An estimate untouched for 14 days. A job stuck "In Progress" for twice your normal duration. Work marked "Complete" but never invoiced. This panel is the smoke alarm — it should usually be short, and when it's long, you know exactly where to push.

**Panel 3 — This-week schedule.** What's scheduled to start, finish, or hit a milestone this week. The forward look that lets you spot a Thursday with three jobs and nobody assigned before it becomes a fire.

**A status vocabulary you can actually keep clean (7 words or fewer).** The pipeline panel is only as honest as your status field. Pick a short, exhaustive list — seven words or fewer — and map everything to it:

1. **Estimate** — quote sent, waiting on the customer
2. **Pending** — customer accepted, scheduled, not started
3. **In Progress** — work is happening now
4. **Complete** — work done, awaiting invoice
5. **Invoiced** — invoice sent, payment not yet received
6. **Paid** — paid in full, job closed
7. **Lost** — estimate declined or job cancelled

Customize for your trade, but hold the line at seven. A vocabulary you can hold in your head is a vocabulary your team keeps clean, and a clean status field is what makes every other panel possible.

**The stale-work alert rule.** You define one threshold per status that matters. A sensible default:

- Estimate in status more than **14 days** → stale (the quote is going cold)
- In Progress longer than **2× your normal job duration** → stale (something is blocking it)
- Complete but not yet Invoiced for more than **3 days** → stale (you finished and haven't billed)
- Invoiced more than **30 days** → stale (becoming a collections problem — Week 8 picks this up)

Start with these, watch for two weeks, and tighten or loosen to match how your business actually runs.

**The data has two possible homes:**

- **Bring-your-own (BYO):** Your jobs already live in Jobber, Monday.com, or a CRM. You connect it read-only using the `connect-a-data-source` skill. A scheduled job reads your open jobs each morning, normalizes the status field to your ≤7 vocabulary, and writes the result to your dashboard's data layer. Your system of record stays where your team already works; your reporting lives on a dashboard you own.

- **Native:** Build a `jobs` table in your own Postgres. Minimum columns: `job_id` (stable, never changes), `customer`, `status` (constrained to your ≤7 list), `value` (numeric), `created_at`, `scheduled_for`, `updated_at`. Two derived fields make Panels 2 and 3 trivial: `days_in_status` = today − `updated_at`, and `is_stale` = your threshold rule per status.

**The Monday-morning habit that replaces the five texts:**

It's Monday, 8 AM. Instead of firing off five "where are we on…?" texts, you open the dashboard you own:

1. **Pipeline by status** — $139K open, $48K still in Estimate. You know where the money is sitting.
2. **Stale-work alerts** — three jobs flagged: two estimates gone cold, one finished job never invoiced. Your morning's three real tasks, handed to you.
3. **This week** — four jobs starting, Thursday is heavy. You move one now, before it's a fire.

Two minutes. No texts.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **Source your jobs and define your status vocabulary** — Owner decision, agent records it. Decide your path: BYO (connect your existing jobs tool read-only) or native (build a `jobs` table in your own Postgres). Also define your ≤7 status vocabulary and write it down — this is the list your entire ops panel groups by. *(No proof required — agent records the decisions.)*

2. **Connect your source using the `connect-a-data-source` skill** — Agent does the technical work, owner provides the key or approves the table design. BYO: the skill connects Jobber, Monday, or your CRM read-only, normalizes status to your vocabulary, and confirms a clean feed of open jobs is reaching your dashboard. Native: the skill creates the `jobs` table with the right columns, adds a few real rows, and confirms the table is reachable. Either way, every row carries a status from your ≤7 list and a dollar value. *(No proof required — agent confirms connectivity.)*

3. **Build the pipeline-by-status panel** — Agent wires the panel, owner loads the page and checks the dollars. On the dashboard you own, build the panel that groups every open job by status and sums the dollar value of each group, with an open total. Verify the dollar figures match your gut sense of what's actually open. **Proof required: screenshot of the live pipeline-by-status panel with dollar totals (not counts) visible.**

4. **Add the stale-work alert panel** — Agent builds the rule, owner confirms it's surfacing real work. Define your stale thresholds, compute `days_in_status` and `is_stale` on each job, and add a panel that lists every flagged job sorted by how long it's been stuck. Confirm it surfaces real stale work — not an empty panel and not a wall of noise. Adjust the thresholds if needed. *(No proof required — agent confirms the panel renders with real data.)*

5. **Add the this-week schedule panel** — Agent wires the filter, owner confirms the forward look is useful. Add a panel filtered to jobs with a start, finish, or milestone date inside the current week. Confirm it gives you the forward look that lets you spot an overloaded day before it becomes a fire. *(No proof required — agent confirms the panel renders.)*

---

## How it fits their stack

- **If they already use a tool (BYO):** Connect your existing jobs tool read-only using the `connect-a-data-source` skill. Jobber: the skill uses the Jobber API (or a Make.com scenario) to list jobs and maps Jobber's job status to your ≤7 vocabulary. Monday.com: the skill reads your Jobs board items (Status, Value, Date columns) via the Monday API. Generic CRM (HubSpot/GHL/Salesforce): pulls open deals/opportunities read-only and maps stage to status. A scheduled sync reads the source each morning, normalizes status and value, computes `days_in_status` and `is_stale`, and writes to your dashboard's data layer. Your team keeps working in their tool; your reporting lives on a dashboard you own and can never be locked out of.
- **If they're going native (own Postgres):** Build a `jobs` table in your own Postgres: `job_id` (stable, never changes), `customer`, `status` (constrained to your ≤7 vocabulary), `value` (numeric), `created_at`, `scheduled_for`, `updated_at`. The dashboard reads this table directly. Compute `days_in_status` (`today − updated_at`) and `is_stale` (your threshold rule per status) at query time. No third-party tool in the loop — the source of record, the aggregation, and the view are all yours.

---

## The AI superpower

The panels show you the state. The `ops-analyst` agent turns that state into a two-minute briefing waiting in your inbox before you even open the dashboard.

Once your Ops Command Center is live, a scheduled job (Make.com, a cron script, or a small task on your server) runs Sunday night or 6 AM Monday. It reads the same pipeline data the panels read, hands it to the agent, and emails you a plain-language briefing. A prompt that works:

```
You are an operations assistant for a {business_type} business.
Using this jobs/orders pipeline data, write a short Monday-morning ops briefing.
Cover:
- Total open pipeline value and job count
- The 3 most urgent stale items and why they're flagged
- What this week's schedule looks like and any overloaded day
- One thing the team should do first today

Data: {pipeline_json}

Format: plain text, 150-200 words, conversational, no markdown, no lists.
```

The briefing lands before you open a single text. You learn the state of your operation in two minutes instead of an hour of chasing.

The second layer arrives once you have a few weeks of data: the `ops-analyst` agent compares this week to your recent history and flags what changed — "your 'In Progress' jobs are averaging 18 days versus your usual 11; you may have a capacity bottleneck," or "four jobs moved to 'Complete' but none reached 'Invoiced' — you finished $31K of work and billed none of it." Because the data is clean and lives on a dashboard you own, the agent catches these things for you.

---

## Safety rails for this week

- **Connect READ-ONLY — the dashboard observes, it does not change job status.** A read-only connection is the only connection. Your jobs tool stays the system of record; the dashboard only reads it. The agent will not wire a connector with write access.
- **Never expose the database to the public internet.** Postgres binds to localhost only. Confirmed during hardening in Week 1. The agent will not open a database port publicly.
- **Every open job must carry a dollar value.** A blank value silently shrinks your pipeline and lies to you. If a value is genuinely unknown, put in a rough estimate. Blanks are not acceptable in a pipeline panel.
- **Lock the status vocabulary.** No free-text statuses. If a job's situation doesn't fit a word on your list, fix the list — not the job. The agent enforces this by constraining the status field at the source.
- **Back up before you change.** Before any schema change to your Postgres tables, the agent takes a `pg_dump`.
- **Tests run against a local/throwaway database — never production.**

---

## Don't want to build it yourself?

Pro Consulting will wire your existing stack (Jobber / Monday / your CRM) read-only into your dashboard — or stand up the native jobs table — build all three panels, set your stale-work thresholds, and ship the Monday-morning AI ops briefing to your inbox. You hold the keys and own every panel; we do the plumbing. One seat per industry per chapter.
