# Week 6 — Sales & Marketing Command Center: Which Lead Source Actually Makes Money

**Hub:** dashboard
**The win (by end of week):** Your conversion-by-source panel is live — you can see which lead source actually closes and at what value.
**What this is (plain):** A Sales & Marketing Command Center is one screen on the dashboard you own that answers three questions: How much money is sitting in open deals right now? Where did all my leads come from this month? And of those sources, which one actually turns into paying customers? Referrals, Google, walk-ins, your sign on the truck — they all get a column, and the dashboard shows you which column wins.
**Why it matters (the pain):** You spend money on marketing every month — the Google ads, the sponsored Little League team, the truck wrap, the listing service. But if someone asked you "which one of those actually brought you a paying customer last quarter," you'd be guessing. You don't know which lead source actually makes money. So you keep paying for all of them, including the ones that have never once turned into a job.

---

## What we're building

This is the third and final reporting panel of Phase 2. Week 4 you built the Finance Command Center (the money that already came in). Week 5 you built the Ops Command Center (the work in flight). Week 6 closes the loop on the front end of the business: where the work comes from, and which sources are worth paying for.

Here is the trap almost every owner is stuck in. You spend marketing dollars across five or six channels. At the end of the month you look at total leads and total revenue, they're both up, so you renew everything. But "total" hides the truth. Inside that total, one source is producing customers who close at 40% and another is producing tire-kickers who close at 4% — and you're paying the same attention (and often the same money) to both.

The Sales & Marketing Command Center splits that total apart. By the end of this week you'll be able to point at a panel on the dashboard *you own* and say: "Referrals close at 38% and average $6,400 a job. Google closes at 9% and averages $2,100. I'm moving budget." That single sentence is worth more than the entire month of building it.

**The four panels you're building:**

| Panel | The question it answers |
|---|---|
| **Open Pipeline ($)** | How much money is sitting in deals I haven't won or lost yet? |
| **Lead Source Breakdown** | Where did this month's leads actually come from? |
| **Conversion Rate by Source** | Of the leads each source sent me, what share became customers? |
| **Win / Loss This Month** | How many deals did I close, and how many did I lose? |

**Why `source` must be a clean field.** Every panel on this screen except one depends on a single field on every lead: `source`. If `source` is messy, this whole Command Center lies to you. A short, fixed list — a dropdown, never a free-text box — is non-negotiable:

1. **Referral** — an existing customer or partner sent them
2. **Google** — search, ads, or Google Business Profile
3. **Walk-in / Drive-by** — saw the shop, the sign, or the truck
4. **Social** — Facebook, Instagram, Nextdoor
5. **Repeat** — a past customer coming back
6. **Directory** — Yelp, Angi, Thumbtack, a listing service
7. **Other** — the catch-all (keep this small; if "Other" is your biggest source, you have a tracking problem, not a marketing one)

Customize for your business, but keep it to a handful and make every lead choose exactly one.

**Reading the conversion panel.** Here's what it looks like once it's live (illustrative numbers):

| Source | Leads | Won | Conversion | Avg deal | Won value |
|---|---|---|---|---|---|
| Referral | 18 | 7 | 38.9% | $6,400 | $44,800 |
| Repeat | 9 | 5 | 55.6% | $4,900 | $24,500 |
| Walk-in / Drive-by | 22 | 4 | 18.2% | $3,100 | $12,400 |
| Google | 41 | 4 | 9.8% | $2,100 | $8,400 |
| Directory | 15 | 1 | 6.7% | $1,900 | $1,900 |

Notice what the shape teaches: Google sent the most leads (41) and almost the least money ($8,400). Referral and Repeat together produced more than all other sources combined on fewer leads. The panel forces the decision rule: **judge a source by won dollars and conversion rate, never by raw lead count.** Lead count is vanity. Conversion-by-value is the truth.

**The data has two paths:**

- **BYO:** Your leads already live in your CRM as opportunities or deals. Connect it read-only using the `connect-a-data-source` skill. Map the CRM's stage field to open / won / lost buckets, and the CRM's source field to your fixed source list. Clean up the source field in the CRM first — convert it to a required dropdown — or the panel inherits the mess.

- **Native:** Build one small `leads` table in your Postgres: `id`, `name`, `source` (constrained to your dropdown list via a CHECK constraint — no free-text ever lands), `stage` (open / won / lost), `value` (numeric), `created_at`, `closed_at` (null until won or lost). Each of the four panels is one SQL query. This is genuinely simpler than wrestling a CRM — and it's yours forever.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **Define your source vocabulary and pick your data path** — Owner decision, agent records it. Write down your fixed source list (the dropdown). Then decide: BYO (connect your CRM read-only) or native (`leads` table in your own Postgres). The most important move here is committing to the source list — every panel depends on it. *(No proof required — agent records the decisions.)*

2. **Connect your source using the `connect-a-data-source` skill** — Agent does the technical work, owner provides the key or approves the table design. BYO: the skill connects your CRM's opportunities/deals read-only and maps stage and source to your vocabulary. Native: the skill creates the `leads` table with a CHECK constraint on `source` so no blank or free-text row can ever land. Confirm a clean feed of leads is reachable by the dashboard. *(No proof required — agent confirms connectivity.)*

3. **Build the lead-source breakdown panel** — Agent wires the panel, owner confirms every lead lands in a real bucket. Render the first panel: count of this month's leads grouped by source. Confirm every lead lands in exactly one source bucket and that "Other" / blank is small. If a big chunk is blank or "Other," fix the source capture before moving on — this panel feeds the next one. *(No proof required — agent confirms the panel renders clean.)*

4. **Build the conversion-by-source panel** — Agent builds the query, owner reads the result. For each source, compute conversion (won leads ÷ total leads) and average won deal value, then rank the table by won dollars. BYO: join the opportunity feed's stage and source. Native: `GROUP BY source` with a count of won over total and an `AVG` of value on won deals. Read the result out loud: which source closes highest, which sends volume but little value. **Proof required: screenshot of the live conversion-by-source panel on your dashboard.**

5. **Add the open-pipeline dollar panel and Win/Loss counters** — Agent wires the final tiles, owner loads the full screen. Render the Open Pipeline ($) panel: sum the value of every opportunity still in an open stage. Add the Win/Loss This Month counters (won vs. lost, reset on the first). The command center now shows, in one screen, what's in flight and what's already decided this month. *(No proof required — agent confirms both tiles render.)*

---

## How it fits their stack

- **If they already use a tool (BYO):** Connect your CRM's opportunities or deals read-only using the `connect-a-data-source` skill. HubSpot: the skill generates a Private App token (read-only on Deals) and pulls every deal with its Deal Stage and Source property. GHL: the skill uses the API key → Opportunities endpoint and maps Pipeline Stage and Source. Salesforce: the skill creates a read-only connected app and maps StageName and LeadSource. In all three, the skill handles two mappings: stage → open / won / lost buckets, and source field → your fixed source list. Your CRM stays the sales team's system of record; the dashboard becomes the source-of-truth for which channel pays. Clean the source field in the CRM first — make it a required dropdown with your short list — or the panel inherits the mess.
- **If they're going native (own Postgres):** Build a `leads` table in the Postgres on your server: id, name, source (constrained to your dropdown list — a CHECK constraint or enum so no free-text or blank ever lands), stage (open / won / lost), value (numeric), created_at, closed_at (null until won or lost). Each panel is one SQL query: Open Pipeline = `SUM(value) WHERE stage in the open set`; Lead Source Breakdown = `COUNT(*) GROUP BY source`; Conversion by Source = count won / count total grouped by source with average value on won deals; Win/Loss = count by stage where closed_at is this month. Add a simple intake form (or a Claude Code-built page) so whoever takes the call logs the lead with its source at first contact.

---

## The AI superpower

Once your leads are flowing into the dashboard you own, the `sales-analyst` agent can read the whole source-and-value picture and tell you things the raw panels only hint at.

Ask it questions like:

- "Across the last two quarters, which lead source produced the highest average won deal value, and how does that compare to what each source costs me?"
- "Referrals close at 38% but only sent 18 leads. Walk-ins sent 22 but close at 18%. If I had one more hour a week, where should I spend it?"
- "Which sources send leads that look like my most profitable past customers, and which send leads that rarely turn into anything?"

The `sales-analyst` agent isn't inventing data — it's reading the same `source`, `stage`, `value`, and date fields the panels use, and reasoning across them the way a sharp sales manager would. With a clean `source` field, it can rank your channels by the thing that actually matters: dollars per lead, not leads per dollar.

**Where this points:** the agent can recommend exactly where your next marketing dollar should go, backed by your own numbers. "Cut the directory listing, put it into a referral bonus" stops being a hunch and becomes a defensible, data-backed decision on a screen you own.

**Phase 3 preview:** Week 7's AI proposal generator and Week 8's AI follow-up sequencer both read this same data. Knowing that referral leads are worth 3× a directory lead lets those tools prioritize — the proposal tool responds faster and the sequencer follows up harder on the leads your own numbers prove are worth the most.

---

## Safety rails for this week

- **Connect READ-ONLY — the dashboard observes, it does not touch your CRM.** A read-only connection is the only connection. Generate a read-only key; if your CRM only offers a full-access key, scope it down or use a read-only role. The agent will not wire a connector with write access.
- **Never expose the database to the public internet.** Postgres binds to localhost only. Confirmed during hardening in Week 1. The agent will not open a database port publicly.
- **`source` must be a dropdown, never a free-text box.** If `source` is a text box, your best channel gets split into a dozen misspelled fragments. Constrain it at the source (CHECK constraint, enum, or dropdown in your CRM). No blanks. No free text. The agent enforces this at the table level.
- **Judge a source by won dollars, not lead count.** The panel is only useful if you read it the right way. Volume is vanity; conversion-by-value is the truth.
- **Back up before you change.** Before any schema change, the agent takes a `pg_dump`.
- **Tests run against a local/throwaway database — never production.**

---

## Don't want to build it yourself?

Pro Consulting will clean the source field in your CRM (or stand up the native leads table), wire all four panels live to the dashboard you own, and hand you a monthly marketing-spend review you can run in five minutes. One seat per industry per chapter, so your competitor down the road can't buy the same build.
