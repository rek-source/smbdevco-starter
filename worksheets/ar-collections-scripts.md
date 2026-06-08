# AR / Collections Script Library

## Before you use these

Paste these scripts into your **Week 8 follow-up agent** so overdue invoices chase themselves — in your voice, automatically, without you having to remember who owes what.

Each script is a fill-in template. The merge fields in curly braces (`{like_this}`) are replaced automatically by the agent once it knows your customer records. You do not type them by hand. You review what the agent drafts, approve it or tweak it, and it goes out.

The agent personalizes the tone per customer — a longtime loyal customer gets the friendly version longer, a new customer gets moved to the firmer version sooner. **You keep the final say on everything.** Nothing sends without your approval until you explicitly tell the agent it can.

These scripts tie to two weeks in your build:
- **Week 4 (finance and AR):** your invoicing data lands in your own database. That's where the agent finds the overdue records.
- **Week 8 (follow-up agent):** your agent runs this cadence automatically, pulling names and amounts from your own data and drafting each message for your review.

---

## The cadence

| Stage | When to send | Tone |
|---|---|---|
| Friendly reminder | Day 3–7 past due | Warm, assumes it's an oversight |
| Firmer request | Day 14–21 past due | Direct, no hostility |
| Payment-plan offer | Day 30–45 past due | Problem-solving, keeps the relationship |
| Final notice | Day 60+ past due | Serious, clear consequences, still professional |

The agent tracks which stage each customer is at. You don't manage the list — your data does.

---

## Script 1 — Friendly Reminder (Day 3–7)

**Subject:** Invoice {invoice_number} — quick note

---

Hi {customer_name},

Just a quick note — invoice {invoice_number} for {amount_due} was due on {due_date} and I don't see a payment recorded yet. Wanted to flag it in case it got lost in the shuffle.

You can pay here anytime: {pay_link}

If you have any questions about the invoice, just reply and I'll sort it out.

Thanks,
{your_name}

---

## Script 2 — Firmer Request (Day 14–21)

**Subject:** Invoice {invoice_number} — still outstanding

---

Hi {customer_name},

I'm following up on invoice {invoice_number} for {amount_due}, which was due on {due_date}. I haven't received payment yet.

If there's an issue with the invoice or something you'd like to go over, let me know and I'll get back to you quickly. Otherwise, I'd appreciate payment at your earliest convenience.

Pay here: {pay_link}

Thanks,
{your_name}

---

## Script 3 — Payment-Plan Offer (Day 30–45)

**Subject:** Invoice {invoice_number} — can we work something out?

---

Hi {customer_name},

Invoice {invoice_number} for {amount_due} is now {days_overdue} days past due. I'd like to get this resolved without it becoming a bigger issue for either of us.

If paying the full balance right now is a problem, I'm open to working out a short payment plan. Reply and tell me what you can do — I'd rather keep things simple between us.

Otherwise, you can pay the full amount here: {pay_link}

Looking forward to hearing from you.

{your_name}

---

## Script 4 — Final Notice (Day 60+)

**Subject:** Final notice — Invoice {invoice_number}

---

Hi {customer_name},

This is a final notice for invoice {invoice_number} for {amount_due}, which is now {days_overdue} days past due.

If I don't receive payment or a response by {final_deadline}, I will need to take next steps to collect this balance. I'd prefer to resolve this directly with you.

Pay here: {pay_link}

Or reply to this message if there's something we haven't talked through.

{your_name}

---

## Merge fields reference

| Field | What it pulls from |
|---|---|
| `{customer_name}` | Customer record in your database |
| `{invoice_number}` | Invoice ID from your invoicing data |
| `{amount_due}` | Outstanding balance on that invoice |
| `{due_date}` | Original due date on the invoice |
| `{days_overdue}` | Calculated by the agent at send time |
| `{pay_link}` | Your payment link (set once in Week 4 setup) |
| `{final_deadline}` | Agent sets this 7 days from send date |
| `{your_name}` | Your name, set in your business brain config |

---

## A note on tone

These scripts are intentionally plain. No exclamation marks, no pressure tactics, nothing that sounds like a debt collector. Professional and direct is what works — it preserves the relationship when the customer pays, and it documents a clean record if it ever goes further.

The agent can adjust formality up or down based on notes in the customer record. If you want a different tone for a particular customer, flag it in the record and the agent will adapt.
