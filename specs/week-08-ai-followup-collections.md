# Week 8 — AI Follow-Up & Collections: Stop Losing Quotes and Chasing Invoices

**Hub:** dashboard
**The win (by end of week):** At least one real automated follow-up or collection message has been sent from your own stack, and you can see it logged.
**What this is (plain):** This is a system that watches two lists you already have on your dashboard: quotes nobody answered, and invoices nobody paid. When a quote has gone quiet for a few days, it sends a friendly nudge that sounds like you wrote it. When an invoice goes past due, it sends a polite reminder. It keeps a respectful schedule, stops the moment someone replies, and taps you on the shoulder when it's time for a real human to call.
**Why it matters (the pain):** Two leaks drain the same business. Quotes die in silence — you sent eight last month, followed up on three, and the other five just went cold because nobody chased them. And invoices age because no one chases them either — the work is done, the money is owed, but the reminder never goes out, so "net 30" quietly becomes "net 90." Both leaks have the same cause: there's no system that remembers to follow up. You're the system, and you're busy.

---

## What we're building

By now you own the whole machine. Week 1 gave you a domain and a server. Weeks 2-3 put a live dashboard on it. Weeks 4-6 filled that dashboard with real panels: a Finance Command Center that knows your receivables and AR aging, a Sales & Marketing panel that knows your open quotes. Week 7 gave you an AI proposal generator that turns a photo and a few spoken words into a signable estimate.

So you can now make quotes fast and you can see what's owed. This week we close the loop on both. We build one system that does the two follow-ups every owner forgets:

1. **Quote follow-up** — chase the estimates sitting in silence so they don't go cold.
2. **Overdue-invoice collections** — chase the money you've already earned so it actually arrives.

Both read straight from panels you already built and already own. Nothing here depends on a vendor's "sequences" feature you rent by the seat. The sequencer lives on your server, reads your data, and sends in your voice. If your CRM disappeared tomorrow, this would keep running, because the intelligence is yours.

**The two sequences at a glance:**

| | Quote follow-up | Overdue-invoice collections |
|---|---|---|
| Reads from | Sales panel (Week 6) — open quotes | Finance panel (Week 4) — AR aging |
| Trigger | Quote sent, no reply | Invoice past its due date |
| Cadence | Day 3 / Day 7 / Day 14 | 30 / 45 / 60 days overdue |
| Tone arc | Warm → helpful → graceful exit | Friendly reminder → firmer → final notice |
| Goal | Get a decision | Get paid |
| Hard stop | On any reply, or after Touch 3 | On payment or any reply, or after Touch 3 |

You're not building two systems. You're building one sequencer that runs two playlists.

**Sequence 1 — Quote follow-up.** This reads the open-quotes view from your Sales & Marketing Command Center: every quote where the status is still "sent" and no reply has come in.

| Touch | Timing | Channel | Tone |
|---|---|---|---|
| Touch 1 | 3 days after the quote was sent | Email | Friendly check-in — confirm they got it, invite questions |
| Touch 2 | 7 days after the quote was sent | Email + SMS | Helpful, lightly time-aware — offer a quick call, surface any blocker |
| Touch 3 | 14 days after the quote was sent | Email, then flag you to call | Genuine, no pressure, graceful — give them an easy out |

After Touch 3 the automation stops and hands the lead to a human. That handoff is the point, not a failure.

**Sequence 2 — Overdue-invoice collections.** This reads the AR-aging view from your Finance Command Center: every invoice past its due date.

| Touch | Timing | Channel | Tone |
|---|---|---|---|
| Touch 1 | 30 days overdue | Email | Friendly reminder — assume it slipped; make paying easy |
| Touch 2 | 45 days overdue | Email + SMS | Polite but firmer — confirm they got it, offer to resend or arrange terms |
| Touch 3 | 60 days overdue | Email, then flag you to call | Clear, professional, final — state the amount, ask for a date |

Every collections message makes paying the easy path: restate the invoice number, the amount, and a direct way to pay. The goal is to be the gentle, consistent reminder a busy customer needs — not a threat. After Touch 3, a human owns it.

**What AI does in each message.** For each touch, the engine reads from the panels you own: who the customer is, what the job or invoice was, how long they've been a customer, what they've spent, whether there's a complaint on record. Then it writes a short message that references the real specifics:

> "Hi Margaret — wanted to make sure the estimate for the kitchen tile work at your Woodland Ave property came through. We quoted $4,200 for the full install including demo. Happy to walk the scope or adjust anything before you decide — just say the word."

Or, for a collections touch:

> "Hi Dave — quick note that invoice #1043 for the deck rebuild ($3,850) shows as past due on our end. If it already went out, you can ignore this. If not, here's the link to pay or I can resend it — whatever's easiest."

These sound like you because they're built from your data. The AI isn't inventing anything; it's assembling true facts into your natural voice.

**How the engine runs.** A small scheduled job on your server. Once a day, early:

1. Read the open-quotes view and the AR-aging view from your own database.
2. Filter each row: is a touch due based on `last_followup_at` and the cadence? Apply the hard rules — skip replies, skip paid, skip high-dollar, skip flagged.
3. Personalize each due touch by calling Claude with the customer's real data and the right tone for that touch.
4. Send via email or SMS from your own accounts.
5. Log the send: stamp `last_followup_at`, bump `followup_count`, and write a row you can see on your dashboard.
6. Hand off anything past Touch 3 by creating a task for a human.

Everything it touches is data you already own and can already see.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **Add followup-tracking fields to your quotes and invoices data** — Agent adds columns, owner confirms the views expose them. On both the quotes data (Week 6 Sales panel) and the invoices data (Week 4 Finance panel), add `last_followup_at` (date) and `followup_count` (number). These two fields are what prevent double-sends and tell the engine which touch is next. BYO: add them as custom properties in your CRM. Native: add the columns to your Postgres tables. Confirm both views expose them before building either sequence. *(No proof required — agent confirms both fields are present.)*

2. **Build the quote follow-up sequence** — Agent builds the first playlist, owner reviews a test send before it touches real data. Build the first playlist: read the open-quotes view, and for each quote with no reply, send Touch 1 at day 3 (email, friendly check-in), Touch 2 at day 7 (email + SMS, helpful and lightly time-aware), Touch 3 at day 14 (email, graceful exit, then flag you to call). Personalize each touch with Claude using the real customer and job data. Stamp `last_followup_at` after each send. The agent tests the sequence against a fake quote before pointing it at real ones. Consult `worksheets/ar-collections-scripts.md` for the tone guide and draft prompts for each touch. *(No proof required — agent confirms the sequence runs clean against the test record.)*

3. **Build the overdue-invoice collections sequence** — Agent builds the second playlist, owner reviews a test send before it touches real invoices. Build the second playlist: read the AR-aging view, and for each invoice past due, send Touch 1 at 30 days (friendly reminder, make paying easy), Touch 2 at 45 days (polite but firmer, offer to resend or arrange terms), Touch 3 at 60 days (final notice, state amount and ask for a date, then flag a human). Each message restates the invoice number, amount, and an easy way to pay. Reminder-first tone — never accusatory. Test against a fake overdue invoice first. *(No proof required — agent confirms the sequence runs clean against the test record.)*

4. **Send one real automated message and confirm it's logged** — Agent points one sequence at one real record, owner confirms arrival and log entry. Choose one real open quote or one real overdue invoice and let the engine send a single real, personalized touch from your own stack. Confirm it arrived, that the personalization references the real customer and job/invoice, and that the send is logged (`last_followup_at` updated, a row visible on your dashboard). **Proof required: screenshot of the sent message plus the log entry on your dashboard.**

5. **Set the stop-on-reply and human-handoff guardrails** — Agent locks in all the hard rules before the system runs wide. Stop the sequence the instant a customer replies (and for collections, the instant an invoice is marked paid). Cap at three touches, then create a visible task for a human. Exclude high-dollar accounts above a threshold you set and any account with a complaint or dispute flag. Suppress overlaps so the quote and collections sequences never hit the same person at once. Apply the `deploy-safely` discipline: run every guard rule through a test before going live on real accounts. *(No proof required — agent verifies each rule fires correctly on test records.)*

---

## How it fits their stack

- **If they already use a tool (BYO):** Trigger the sequences from your CRM. HubSpot / GoHighLevel / Salesforce: use the tool's native Workflows/Flows to fire on "quote sent" and "invoice overdue," with Wait steps at the cadence (3/7/14 days for quotes; 30/45/60 for collections). For the AI voice, route the touch through a Make.com scenario reading your CRM read-only — CRM trigger → Claude API for personalization → send — so you keep your CRM workflows but gain owned-voice messages. The CRM is the trigger source; you still own the dashboard log and the AI prompt.
- **If they're going native (own Postgres):** Run a scheduled job on your own server. Once a day it reads your Postgres directly — the open-quotes view (Week 6) and the AR-aging view (Week 4) — filters each row against the cadence and the hard rules (skip replies, skip paid, skip high-dollar, skip flagged), calls the Claude API to write each due touch in your voice, sends via your own email/SMS accounts, then stamps `last_followup_at`, bumps `followup_count`, and logs the send to a table your dashboard shows. Everything it touches is data you already own.

---

## The AI superpower

The whole trick is turning one row of structured data into a message that sounds personally written — and tuning the tone to who the customer is.

The input is just facts you already own:

```
Customer: Margaret Henderson  (customer since 2021, ~$38K lifetime, no complaints)
Job: Kitchen tile install, $4,200, quote sent 7 days ago, no reply
Sequence: quote follow-up, Touch 2
```

The output is a message that reads like you sat down and thought about Margaret specifically — referencing the Woodland Ave job, the $4,200, the demo scope — not a generic "just following up."

Because the customer's full history sits in your own dashboard, Claude shades the tone to fit:

- A loyal customer who's spent $38K over four years gets a warm, familiar note.
- A brand-new lead from a Google ad gets a clean, professional introduction.
- An overdue invoice gets a reminder that assumes good faith first, then firms up only with age.

Same engine, different voice — driven by the structured data you connected in Weeks 4-6. The AI never invents a fact; it only assembles the true ones into your natural voice. That's why this works on a stack you own: the source of truth and the brain that writes from it are both yours.

---

## Safety rails for this week

- **Stop on reply — build this first.** The single most important rule. If someone answers and the robot sends Touch 2 anyway, you look like a spam cannon. Build the reply-check before you build a single send. The agent will not deploy either sequence without a working stop-on-reply check.
- **Stop on payment.** For collections, the instant an invoice is marked paid in your Finance panel, that customer drops out of the sequence. Never let a reminder go out for money that already arrived. The engine reads the current AR-aging view every run — never a stale snapshot.
- **Human handoff after the sequence.** Three touches, then a person. The machine never escalates past Touch 3 on its own. After that it creates a visible task for you and goes quiet.
- **Never auto-chase high-dollar accounts.** Set a dollar threshold (you pick it). Above it, the sequencer doesn't send; it flags you to make the call personally. Big quotes and big invoices deserve a human voice.
- **Never auto-chase complaint or sensitive accounts.** If a customer has a complaint, a dispute, or a flag on their record, exclude them from both sequences. Collections and conflict don't mix on autopilot.
- **One sequence per customer at a time.** Don't let the quote sequence and the collections sequence both hit the same person in the same week. Suppress overlaps.
- **Apply the `deploy-safely` discipline.** Before this system touches any real account, every guard rule runs against test records first. The agent will not skip the test pass.

---

## Don't want to build it yourself?

We'll build both sequences on your stack and tune the voice. Pro Consulting — one seat per industry per chapter.
