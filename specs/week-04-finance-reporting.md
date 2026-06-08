# Week 4 — Finance Command Center: Your Money, On One Screen

**Hub:** dashboard
**The win (by end of week):** Your AR-aging tile is live and accurate — you can answer "who owes us money and how old is it?" in 30 seconds, and the total matches your accounting software to the dollar.
**What this is (plain):** The Finance Command Center is one screen on the dashboard you already own that answers four money questions at a glance: how much did we bring in this month, who owes us money and for how long, how much cash is on hand, and are we making money. The numbers come straight from your accounting software (read-only) or from your own database — you don't retype anything.
**Why it matters (the pain):** Right now, answering "who owes us money?" means opening QuickBooks, running a report, squinting at it, and hoping it's current. Or worse — it's a feeling in your gut, not a number. You find out an invoice is 60 days late when the customer mentions it, not when it crossed 30. Money slips through the cracks because nobody is looking at the right screen on the right day.

---

## What we're building

Weeks 1 through 3 stood up the thing that matters most: a dashboard you own, on your domain, on your server. That's the hard part, and you did it. Now we start putting real numbers on it.

We start with money, because money is the panel you'll look at every single day for the rest of the time you run this business. This is Phase 2 of the program — wiring your reporting. Over the next three weeks you'll build three command centers (Finance this week, Ops next week, Sales the week after). Finance comes first because it's the one that, if you only ever look at one screen, this is the screen.

Here's the important part, and it's the whole thesis of this program: you are not building another login to another rented tool. You already pay QuickBooks (or Xero) and they already hold your numbers. Good — keep them. But the dashboard — the place where your money, your jobs, and your leads all show up on one screen, side by side, the way YOU want to see them — that lives on the server you own. Your accounting software is a source. The command center is yours.

By the end of this week you can walk up to your dashboard and answer four questions in under a minute:

- **Did we make more or less this month than last month?**
- **Who owes us money, and how old is it?**
- **How much cash do we actually have right now?**
- **Are we roughly profitable, or just busy?**

**The four panels you're building:**

**Panel 1 — Revenue: this month vs. last month.** Two numbers and the difference between them. This month to date, last month through the same day, and the delta. One decision to make first: are you reporting on *invoiced* revenue (what you billed) or *collected* revenue (what actually hit the bank)? Both are valid; they are not the same number. Label the tile so nobody guesses.

**Panel 2 — AR Aging: who owes what, and how old.** Unpaid invoices sorted by how long they've been unpaid, bucketed into Current / 1–30 / 31–60 / 61–90 / 90+ days. A summary tile (total dollars per bucket) plus a detail list (customer, invoice, amount, days outstanding) sorted oldest-first. The moment this is on your screen, you already know your Friday.

**Panel 3 — Cash on hand / trend.** One number: how much money is in your operating account right now. If your source exposes a bank balance, pull it. If not, set it manually each Monday and label it "as of Monday." Add a 6-week trend if you can — the number tells you if you can make payroll, the trend tells you if you're quietly bleeding.

**Panel 4 — A simple profit signal.** Money in (this month) minus money out (this month). Revenue collected minus expenses paid, month to date. Green means you kept money this month; red means you spent more than you brought in. Label it plainly: "Cash in − cash out, this month. Not a tax figure." Honesty on the label is what makes a tile trustworthy.

**The data has two possible homes, and either way you own the dashboard:**

1. **Bring Your Own accounting (BYO):** Your numbers live in QuickBooks Online or Xero. Connect them read-only — a key that can look but never touch. Your server pulls invoices, payments, and balances on a schedule (say, hourly), stores a copy, and renders the panels. You keep using QBO/Xero exactly as you do today.

2. **Native:** Your numbers live in your own Postgres on your own server, in two simple tables — `invoices` and `payments`. Your dashboard computes the panels directly from those tables.

Most members start BYO because the data is already in QuickBooks. Either way, the dashboard and the AI on top are yours regardless of where the raw numbers live.

**AR-aging example — what the detail list looks like, sorted oldest-first:**

| Customer | Invoice | Amount | Issued | Days outstanding | Bucket |
|---|---|---|---|---|---|
| Valley Plumbing | INV-1041 | $8,750 | Mar 18 | 78 | 61–90 |
| Henderson, Margaret | INV-1067 | $3,200 | Apr 05 | 45 | 31–60 |
| Coastline Café | INV-1072 | $1,480 | Apr 22 | 32 | 31–60 |
| Reyes Construction | INV-1088 | $5,600 | May 09 | 14 | 1–30 |
| Northgate HOA | INV-1095 | $2,100 | May 28 | 0 | Current |

And the summary tile above it:

| Bucket | Total | Count |
|---|---|---|
| Current | $2,100 | 1 |
| 1–30 days | $5,600 | 1 |
| 31–60 days | $4,680 | 2 |
| 61–90 days | $8,750 | 1 |
| 90+ days | $0 | 0 |
| **Total AR** | **$21,130** | **5** |

**The Friday AR-aging ritual.** A dashboard you don't look at is wallpaper. Every Friday morning, before anything else, open the AR-aging panel. Anything 30 days or older gets a follow-up *that same day*. 1–30 days: a friendly email. 31–60 days: a personal email or text. 61–90 days: pick up the phone, offer a payment plan. 90+: decide if it's collections. This ritual runs by hand for four Fridays — then Week 8 builds the machine that does it for you.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **Identify your money source** — Owner decision, agent records it. Decide where your finance numbers come from: QuickBooks Online or Xero (BYO path), or your own Postgres tables (native path). Write down which path you're taking and whether "revenue" means invoiced or collected. This determines every step after it. *(No proof required — agent records the decision.)*

2. **Connect your source using the `connect-a-data-source` skill** — Agent does the technical work, owner provides the key or approves the table design. BYO: use the `connect-a-data-source` skill to generate a read-only key in your accounting software and wire it to your dashboard. Native: the skill creates `invoices` (id, customer_id, amount, issued_date, due_date, status) and `payments` (id, invoice_id, amount, paid_date) tables in your Postgres and confirms they're reachable. Either way, a clean feed of invoices and payments is now flowing into the dashboard you own. *(No proof required — agent confirms connectivity.)*

3. **Build the revenue panel (this month vs. last)** — Agent wires the tile, owner loads the page. Add the first tile: total revenue month-to-date next to the same figure through the same day last month, plus the delta in dollars and percent. BYO: pull from your QBO/Xero invoices or payments. Native: `SUM` your invoices or payments by month. Label the tile with the revenue definition you chose in Step 1. *(No proof required — agent confirms the tile renders with a real number.)*

4. **Build the AR-aging tile** — Agent builds and wires, owner confirms it matches reality. Add the summary (dollars and count per bucket: Current, 1–30, 31–60, 61–90, 90+) and a detail list (customer, invoice, amount, days outstanding) sorted oldest-first. Age each invoice from its due date if you have payment terms, or its issue date if you don't — pick one and apply it everywhere. **Proof required: screenshot of the live AR-aging tile on your dashboard.**

5. **Add cash on hand and the profit signal** — Agent adds tiles, owner sets the Monday figure if needed. Add the cash-on-hand number (pulled from your source if available, or manually set each Monday — label it either way). Add the profit-signal tile: money in minus money out, month to date, with the plain-language label. *(No proof required — agent confirms both tiles render.)*

6. **Reconcile the numbers to reality** — Owner opens accounting software side by side, agent checks every figure. Open QBO/Xero (or your raw tables) next to the dashboard. Confirm total AR matches to the dollar, revenue this month matches, and cash on hand matches your bank. Hunt down any gap — usual suspects are credit memos, partial payments, and voided invoices. A dashboard nobody trusts is wallpaper; this is the step that earns trust. **Proof required: screenshot or written confirmation that AR total on the dashboard matches your accounting source to the dollar.**

---

## How it fits their stack

- **If they already use a tool (BYO):** Connect QuickBooks Online or Xero to your dashboard read-only using the `connect-a-data-source` skill. QBO: Settings → Apps/Developer → create a connection and grant read-only scopes for invoices and payments; the agent pastes the credentials into your server's environment (never the front end). Xero: Settings → Connected Apps → authorize, granting read access to Invoices, Payments, and Bank Summary. Then map the data to your panels: Invoices → Revenue (this month vs. last) and AR Aging; Payments → the collected-revenue and profit-signal tiles; Bank Summary → Cash on Hand. Pull on a schedule (hourly is plenty), store a local copy, and render from the copy so a slow API never blanks your dashboard.
- **If they're going native (own Postgres):** Build two tables in your own Postgres: `invoices` (id, customer_id, amount, issued_date, due_date, status) and `payments` (id, invoice_id, amount, paid_date). Revenue this month = `SUM(amount)` on invoices issued since the 1st, compared to the same span last month. AR Aging = unpaid invoices grouped by `(today − due_date)` into the 0 / 1–30 / 31–60 / 61–90 / 90+ buckets. Cash on hand = a manually-set figure you update Monday, or a running `SUM(payments) − expenses` if you track outflows. Profit signal = payments this month − expenses this month. You own the table, the math, and the tile end to end.

---

## The AI superpower

Once the Finance Command Center is live, you can point the `finance-analyst` agent at the same data feeding your panels and ask plain-English questions instead of building reports:

- "Which invoices are over 30 days late, and how much is that in total?"
- "Sort my overdue customers by how much they owe and how late they are."
- "Who's been late before? Flag any repeat slow-payers in my AR list."
- "Draft a friendly but firm follow-up note to Valley Plumbing about INV-1041 — they're at 78 days and this is the second reminder."

The `finance-analyst` agent can only work with the data you actually have. That's exactly why this week is about getting clean invoices and payments into a place you own — it gives the agent something true to read.

**Week 8 preview:** This is the seed of your AI Followup & Collections system. Right now you do the Friday AR ritual by hand and maybe ask the agent to draft a note. In Week 8 you'll wire that into an automatic sequencer: it watches the AR-aging data you built this week, drafts the 30-day follow-up in your voice, sends it, and only pulls you in when a human touch is needed. The Friday ritual you start this week is the manual version of the machine you'll build then.

---

## Safety rails for this week

- **Connect READ-ONLY — never expose write access to your dashboard.** A connector only ever needs to read. Generate a read-only key. If QBO or Xero only offers a full-access key, treat it like cash and store it where only the server can reach it — never in front-end code. The agent will refuse to wire a connector with write access.
- **Never expose the database to the public internet.** Postgres binds to localhost only — confirmed during hardening in Week 1. All queries from the dashboard go through the application layer on the same server. The agent will not open a database port publicly.
- **Reconcile to the dollar before calling it done.** If the dashboard says $21,130 outstanding and QBO says $19,400, your team will trust neither. Reconcile before you trust the numbers — that's literally Step 6. A dashboard nobody trusts is wallpaper.
- **Back up before you change.** Before any schema change to your Postgres tables, the agent takes a `pg_dump`. This is the same rule from Week 2 and it does not get relaxed.
- **Never hard-code a number.** Typing a dollar figure into the tile is not connecting data. The number must come from a query or a connector so it changes when the business changes.
- **Tests run against a local/throwaway database — never production.** Never run a test query against the live database.

---

## Don't want to build it yourself?

Pro Consulting will wire your accounting source into your dashboard read-only, build all four finance panels, and reconcile them to your books so you trust the numbers from day one — then hand you the keys. One seat per industry per chapter, so your competitor down the road can't get the same build.
