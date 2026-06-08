# Week 13 — Churn & Win-Back Alerts: Catch Customers Before They're Gone

**Evergreen system (Systems Library)**
**The win (by end of week):** A rule flags customers whose silence exceeds their own normal buying gap, and a check-in message fires to the first batch. Measure: first win-back sequence triggered and at least one quiet customer re-engaged.
**What this is (plain):** A Churn Alert watches how long it's been since each customer last bought, and when someone goes silent longer than usual, it raises a flag and sends them a friendly "come back" offer — automatically.
**Why it matters (the pain):** Customers rarely fire you with a phone call. They just stop. Six months later you notice Mrs. Lee hasn't been in, but by then she's loyal to the new place down the street. The relationship didn't end with a fight — it ended with silence you never saw.

---

## What we're building

Winning a brand-new customer costs far more than keeping one you already earned. Yet most lost customers are never lost on purpose — they drift, you don't notice, and by the time you do, they've replaced you. This system makes the silence visible and acts on it while there's still a relationship to save.

The single biggest mistake is one global rule like "no purchase in 90 days." A customer who buys weekly and a customer who buys once a year are both "90 days quiet" — but one is fine and one is already gone. Define quiet relative to each customer's own cadence:

| Customer's normal gap | Flag when silent for |
|---|---|
| Buys ~weekly | 3-4 weeks |
| Buys ~monthly | 2-3 months |
| Buys ~quarterly | 5-6 months |
| Buys ~yearly | 14-15 months |

The rule is roughly: flag when the current gap is meaningfully longer than this customer's usual gap. Personal, not one-size-fits-all.

When a customer trips the flag, a short escalating sequence runs — not a single blast:

1. **The check-in** — no discount, just "we've missed you, everything okay?" Sometimes the relationship just needs a touch.
2. **The soft offer** — a modest, time-boxed reason to come back.
3. **The strong offer** — your best win-back deal, clearly final.

Stop the moment they re-engage. Cap it: if all three land with silence, move them to "dormant" and stop spending on them.

Some customers churned for a reason — chronic late payers, constant complainers, jobs that lost you money. Tag those and exclude them from win-back. The goal is recovering good relationships, not chasing every departure.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **Pull each customer's last purchase date and normal gap** — Agent queries, owner reviews. The agent queries your sales history (from your own Postgres or a BYO CRM using the `connect-a-data-source` skill) to get each customer's last-purchase date and average interval between purchases. The agent presents a summary — top 20 customers by lifetime value, sorted by how long they've been quiet relative to their own average. This is the baseline "quiet" is measured against. *(No proof required — agent confirms the query returns clean data.)*

2. **Define your relative quiet rule and exclusions** — Owner decides, agent encodes. Owner reviews the summary and sets the multiplier for the flag rule (e.g. "flag when current gap is more than 2x this customer's average"). Owner also names any customers or customer types to exclude from win-back — do-not-contact tags, bad-debt accounts, or anyone the owner doesn't want back. The agent writes these as filters into the query or into a `winback_exclusions` table. *(No proof required — agent confirms the rule and exclusions are saved.)*

3. **Write the three-step win-back ladder** — Agent drafts, owner approves. The agent drafts all three messages: the no-discount check-in, the soft offer with a time limit, and the strong final offer. Owner reads and edits each one — they should sound like you wrote them, not a marketing agency. Decide the spacing (e.g. check-in on day 0, soft offer on day 7, strong offer on day 14) and the stop condition (re-engagement or sequence complete, whichever comes first). *(No proof required — owner approval is the gate.)*

4. **Run the flag, send the first batch, and track re-engagement** — Agent runs, owner monitors. The agent runs the quiet-customer query against your live data, generates the flagged list ranked by lifetime value (so the best offers go to the best at-risk relationships), and sends the check-in to the first batch. The agent logs every send and every response in a `winback_queue` table in your own database. When a customer re-engages (books, replies, purchases), the sequence stops for them automatically. **Proof required: screenshot of the flagged list and confirmation that the first check-in batch was sent with a count of messages delivered.**

---

## How it fits their stack

- **If they already use a tool (BYO):** HubSpot, Klaviyo, Mailchimp, and many CRMs support "days since last purchase/activity" segments and triggered flows. The agent builds a per-customer quiet rule (not a global threshold) and an escalating win-back automation inside the tool you already pay for, using the `connect-a-data-source` skill to pull the purchase history in read-only.
- **If they're going native (own Postgres):** The agent writes a nightly job that queries orders for each customer's last purchase date and average gap, flags anyone past their personal threshold into a `winback_queue` table, and steps them through the ladder — all inside your own database. The `winback_queue` tracks step number, send timestamp, and re-engagement status so the ladder always knows where each customer is.

---

## The AI superpower

With purchase history in your own data, the agent can find the quiet leavers a human scan would miss:

- "List customers whose gap since last purchase is now more than double their own historical average."
- Draft a win-back message that references what they actually bought before, so it reads personal, not mass-mailed.
- Rank the flagged list by lifetime value so you spend your best offer on your best at-risk relationships first.

The AI works from each customer's real cadence, which is why a clean purchase history matters more here than anywhere.

---

## Safety rails for this system

- **Never bulk-message the whole list.** Win-back is targeted, not broadcast. The agent will not send the win-back sequence to customers who haven't tripped the relative quiet rule.
- **Exclusion list is checked before every send.** Do-not-contact tags are hard blocks — the agent will not send to a flagged customer under any circumstances.
- **No automated purchases or credits applied.** The win-back sequence sends messages. It does not apply discounts, create invoices, or modify accounts without the owner reviewing and approving.
- **The sequence stops the moment someone re-engages.** The agent checks re-engagement status before every step. A customer who responds or buys does not receive the next step.
- **Never commit sending credentials.** Twilio, SendGrid, or equivalent keys live in `.env` only.
- **Test the flag query on a small sample before running against the full list.** The agent runs the quiet-customer query on a 10-customer subset first, shows you the results, and gets your approval before running it against everyone.

---

## Don't want to build it yourself?

Pro Consulting computes per-customer churn signals from your sales history and stands up the win-back ladder on your stack, with do-not-contact tagging baked in. You own the model and the contact data.
