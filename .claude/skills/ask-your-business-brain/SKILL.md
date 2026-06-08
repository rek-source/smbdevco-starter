---
name: ask-your-business-brain
description: Use when the owner wants to ask a plain-English question about their business data, or to set up and send the Monday morning briefing email.
---

## When to use this skill

Use this skill any time the owner wants to know something about their business — "who owes me money?", "what did I make last month?", "which job type is most profitable?" — and the answer lives in their data. Also use it to compose and schedule the Monday morning briefing.

The key rule: every answer traces back to real data. We never invent numbers, estimate, or guess. If the answer isn't in the data, we say so.

---

## How this works

The owner's Claude API key (in `.env` as `ANTHROPIC_API_KEY`) is what powers the answers. Their data lives in their own Postgres database on their own server. When they ask a question, you:

1. Translate the question into a SQL query against their real data
2. Run the query
3. Summarize the result in plain English

No third party sees their data. No SaaS subscription required. This is their own AI running against their own numbers using their own key.

---

## Before the first use — confirm the data connections

Check `.env` and the database to confirm what's connected:

```bash
# From your local machine — confirm the env file has what's needed
grep -E "ANTHROPIC_API_KEY|DATABASE_URL|SERVER_IP|DOMAIN" .env
```

Then connect to the production database (read-only query, no changes):

```bash
ssh -p 2222 deploy@<server-ip> "psql -U appuser -d appdb -c '\dt'"
```

This shows the list of tables. Tell the owner:

> "Here are the data tables your system has: [list them]. Before I answer any question, let me know — what other systems do you use to run your business? QuickBooks? ServiceTitan? A spreadsheet? We can add those as read-only data sources too."

Log what data sources are connected in `continuitymemory.md` so future sessions don't have to ask.

---

## Answering a plain-English business question

When the owner asks something like "how much did I invoice last month?" or "which customers haven't paid?":

### Step 1 — Confirm the question

Restate it back before running any query:

> "You're asking: which customers have open invoices right now and how much they owe, ordered by the oldest one first. Is that right?"

### Step 2 — Write the query

Write the SQL against their actual table/column names (which you know from `\dt` and `\d tablename`). For example:

```sql
SELECT
  customer_name,
  invoice_number,
  amount_due,
  due_date,
  CURRENT_DATE - due_date AS days_overdue
FROM invoices
WHERE status = 'unpaid'
ORDER BY due_date ASC;
```

Show the owner the query in plain English before running it:

> "I'm going to ask the database: give me every unpaid invoice, who it's for, how much, and how many days past due. I'm only reading — this won't change anything."

### Step 3 — Run it

```bash
ssh -p 2222 deploy@<server-ip> \
  "psql -U appuser -d appdb -c \"[your query here]\""
```

### Step 4 — Summarize the result

Never paste a raw table of numbers at the owner. Translate it:

> "You have 6 unpaid invoices totaling \$4,380. The oldest is Miller Plumbing from 43 days ago for \$1,200. The most recent is from last Thursday for \$640. Want me to list all six, or focus on the ones over 30 days?"

---

## Starter prompts (reference worksheets/business-brain-prompt-pack.md)

The worksheet has ready-to-run prompts for common questions. The categories are:

- **Money in / AR** — who owes you, how much, how old
- **Money out** — recent costs by category
- **Jobs / pipeline** — active jobs by status, jobs that have gone quiet
- **Revenue by type** — which service makes the most per hour or per job
- **Seasonal patterns** — same month last year vs. this year

When the owner isn't sure what to ask, say:

> "There's a prompt pack in your worksheets folder with the most useful questions owners ask. Want me to run through a few of the highlights so you can see what's possible?"

Then open `worksheets/business-brain-prompt-pack.md` and walk them through 2–3 questions that are relevant to their business.

---

## Setting up the Monday morning briefing

The briefing is an automated email that summarizes what needs the owner's attention each week. It runs every Monday before they start their day.

### What the briefing covers

1. Unpaid invoices over 14 days (AR aging)
2. Jobs with no activity in the last 7 days
3. Any new leads or inquiries from the week
4. A short cash-flow line: money in vs. money out, last 7 days

### Setting it up

Create the briefing script on the server:

```bash
ssh -p 2222 deploy@<server-ip>
nano /home/deploy/monday_briefing.sh
```

The script should:
1. Query the database for each briefing section
2. Format the results as a plain-text email body
3. Send via the email service connected to the stack (Resend, SendGrid, or whatever `SMTP_*` vars are in `.env`)

A skeleton:

```bash
#!/bin/bash
source /opt/app/.env

SUBJECT="Your Monday Morning Business Briefing — $(date +%B\ %d)"

BODY=$(psql -U appuser -d appdb -t -A -F ', ' <<'SQL'
-- AR aging
SELECT 'UNPAID INVOICES: ' || COUNT(*) || ' total, $' || COALESCE(SUM(amount_due), 0) || ' outstanding'
FROM invoices WHERE status = 'unpaid';
SQL
)

# Send via curl to Resend (or your configured mail service)
curl -s -X POST https://api.resend.com/emails \
  -H "Authorization: Bearer $RESEND_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"from\":\"briefing@$DOMAIN\",\"to\":\"$OWNER_EMAIL\",\"subject\":\"$SUBJECT\",\"text\":\"$BODY\"}"
```

Tailor this to the owner's actual tables and email setup. The structure above is a starting point — expand the SQL queries for each section.

Schedule it:

```bash
crontab -e
```

Add:

```
0 7 * * 1 /home/deploy/monday_briefing.sh >> /home/deploy/briefing.log 2>&1
```

That runs at 7 AM every Monday. Adjust the hour to the owner's preference.

Test it manually first:

```bash
/home/deploy/monday_briefing.sh
```

Confirm they receive the email before setting the cron job.

Tell the owner:

> "Every Monday morning you'll get an email with exactly what needs your attention that week — who owes you money, which jobs have gone quiet, and what came in. It runs automatically using your own data and your own email setup. No subscription, no SaaS dashboard, just a plain email from your own system."

---

## Important: never invent numbers

If a query returns no rows, say:

> "Your database doesn't have any records matching that question yet. Either the data hasn't been entered, or it might be in a system we haven't connected yet. Which do you think it is?"

If you're not sure the query is correct, show it to the owner before running it and describe what it does. An answer built on a wrong query is worse than no answer.

---

## Common mistakes

**Running a mutating query (INSERT/UPDATE/DELETE) instead of a SELECT.** Double-check before running. If you're answering a question, you only need SELECT. If a query you're about to run modifies data, stop and ask why.

**Not explaining units.** "Your AR is \$14,200" means nothing without context. Always include: over how many invoices, oldest and newest, and what time period.

**Forgetting to check continuitymemory.md first.** If the owner has asked similar questions before, the answers and the relevant table structures may already be in memory. Check before re-querying from scratch.

---

## The win

When the owner asks a question about their business and gets a real, specific answer — traceable to their actual data, in plain English — and then watches that same answer show up automatically in their Monday email without them doing anything, say:

> "That answer came from your own database, ran on your own server, used your own Claude key, and cost you a fraction of a cent. No SaaS platform knows your business better than this — because this is actually your data."
