# Week 3 — Connect Your Data: Your First Live Tile

**Hub:** dashboard
**The win (by end of week):** One real number from your business is live on a dashboard you own, and it refreshes automatically.
**What this is (plain):** A dashboard is one screen that shows the few numbers you actually care about. This week you light up the very first one — a real number, from your real business — on the dashboard that lives on YOUR server, at YOUR domain.
**Why it matters (the pain):** Right now, when you want to know "how much did we invoice this month" you log into QuickBooks, squint at a report, and copy a number into your head. Tomorrow it's stale and you do it again. Nobody on your team sees the same number at the same time. A dashboard you own ends that.

---

## What we're building

Week 1 you bought your domain and stood up a server you hold the keys to. Week 2 you got a dashboard shell live at that domain — but right now it's an empty frame. A beautiful, empty frame.

This week it stops being a demo and starts being yours. You put one real number from your actual business on it, and you make that number update on its own.

That is the whole game. Everything after Week 3 — your finance panel, your jobs pipeline, your AI that answers questions — is just more tiles on this same surface. If you can get one tile to render and refresh, you can get fifty. You do one this week, together, slowly.

**The big idea — your dashboard is an aggregation layer.** The dashboard you own is not another place to store data. It is a place to *gather* data and *show* it. It sits on top of wherever your data already lives and pulls the numbers together onto one screen. That means there is no fight between "own your own data" and "I already pay for HubSpot." Both are fine. Your data can live in your own Postgres *or* stay in a CRM you already run and get pulled in read-only. Either way, you own the dashboard and you own the AI on top of it. The aggregation layer is the asset.

**Two paths — pick one:**

- **Path A — Connect a read-only key (BYO connector):** Your real numbers already live in a SaaS CRM (HubSpot, GoHighLevel, QuickBooks Online). Generate a read-only API key in that tool, paste it into your dashboard's settings, and map one field to one tile. Use this path if you don't want to re-enter anything.
- **Path B — Model a small table in your own Postgres (native):** You don't have a CRM, or the number you want isn't in one. Create a small table in the Postgres database on your own server, put a few rows in it, write one query, and render the tile from that query. Use this path if the metric lives in a spreadsheet or your head today.

Both paths end in the same place: a real number, on your screen, that refreshes itself.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **Pick your first data source and define your metric** — Owner decision, agent records it. Decide where this week's number comes from: a CRM you already run (Path A) or your own Postgres (Path B). Then pick exactly ONE metric and write down its exact definition. Good first tiles — pick a number you'd actually glance at on a Monday:
   - Invoiced this month (dollars)
   - Open estimates (count)
   - New customers this month (count)
   - Outstanding receivables (dollars)
   - Jobs scheduled this week (count)

   The definition matters. "Invoiced this month" = sum of invoice totals dated this calendar month. Write it down so the query or connector can be exact. *(No proof required — agent records the decision.)*

2. **Connect it read-only (Path A) or model it natively (Path B)** — Agent does the technical work, owner provides the key or approves the table design.
   - *Path A:* Generate a READ-ONLY API key in your CRM (HubSpot: Settings → Integrations → Private Apps → create app with read-only scopes → copy the token; GoHighLevel: Settings → API Keys → generate key; QuickBooks Online: connect via OAuth and grant read-only accounting access). Paste the key into your dashboard settings. Never grant write access.
   - *Path B:* The agent creates a small table in your own Postgres (e.g. `invoices` with `amount` and `invoiced_on` columns), adds a few real rows, and writes one query that returns your metric. Either way, the agent confirms the number is now reachable by the dashboard. *(No proof required — agent confirms connectivity.)*

3. **Render one real tile on your dashboard** — Agent wires the tile, owner loads the page. Drop a single tile on your dashboard and point it at the connected number — not a placeholder, not a hard-coded value. Load your domain and confirm the tile shows the real number, and that it matches what you can verify by hand (check it against QuickBooks, your spreadsheet, or the raw database). **Proof required: screenshot of the live dashboard with the real number visible.**

4. **Confirm the tile refreshes automatically** — Agent sets the schedule, owner changes a data row and waits. Set the tile (or the job feeding it) to refresh on a schedule appropriate to the metric: nightly for receivables, every 15 minutes for a live count. Then: change the underlying data (log a test row, add a test invoice, move a deal). Wait for one full refresh cycle *without* reloading manually. Confirm the tile updated on its own. Then delete your test data — a dashboard is only useful if every number on it is true. *(No proof required — agent confirms the schedule fired.)*

---

## How it fits their stack

- **If they already use a tool (BYO):** Connect a read-only API key from a CRM you already run. HubSpot: Settings → Integrations → Private Apps → create app with read-only scopes → copy the token → paste in your dashboard settings. GoHighLevel: Settings → API Keys → generate key → paste in settings. QuickBooks Online: connect via OAuth and grant read-only accounting access. Then map exactly one field (e.g. QBO invoice totals → "Invoiced this month") to one tile. Read-only only — never grant write access.
- **If they're going native (own Postgres):** Build the source in the Postgres on your own server. Create a small table (e.g. `invoices` with `amount`, `invoiced_on` columns), insert a few real rows, and write one query that returns your metric (e.g. `SELECT SUM(amount) FROM invoices WHERE date_trunc('month', invoiced_on) = date_trunc('month', now())`). Point one dashboard tile at that query and set it to re-run on a schedule. You own the source end-to-end.

---

## The AI superpower

A tile shows you a number. The AI on top of your dashboard lets you *ask* for one.

The moment your data is connected — read-only from your CRM or native in your Postgres — the agent can reason over it and answer in plain English:

- "How does this month's invoiced total compare to the same month last year?"
- "Which week this quarter had the most new customers?"
- "Show me the three biggest outstanding receivables."

The key word is *connected*. The AI cannot invent a number that isn't wired in. That's exactly why Week 3 is about wiring in the first real one — every tile you connect becomes another thing you can simply ask about.

**Week 9 preview:** Once finance, ops, and sales data are all flowing into the dashboard you own, the `ask-your-business-brain` skill points the AI at the whole picture — "where are we wasting money, what's stuck, what's our close rate" — answered over live data, on your server, owned by you. It starts here, with one tile.

---

## Safety rails for this week

- **Connect READ-ONLY — never expose write access to your dashboard.** A connector only ever needs to read. Generate a read-only key. If the CRM only offers a full-access key, scope it down or use a read-only role. Your dashboard should never be able to change data in your CRM. The agent will refuse to wire a connector with write access.
- **Never expose the database to the public internet.** Postgres binds to localhost only — confirmed during hardening in Week 1. All queries from the dashboard go through the application layer on the same server. The agent will not open a database port publicly.
- **Tests run against a local/throwaway database — never production.** If you are writing queries or wiring connectors, test them locally in Docker first. Never run a test query against the live database.
- **Delete test data before calling the tile done.** If you logged a test row to prove the refresh works, remove it. A dashboard is only useful if every number on it is true.
- **Never hard-code the number.** Typing "47" into the tile is not connecting data. The number must come from a source (a query or a key) so it changes when the business changes. The agent will not accept a static value as a tile.
- **Back up before you change.** Before any schema change to your Postgres tables, the agent takes a `pg_dump`. This is the same rule from Week 2 — it does not get relaxed.

---

## Don't want to build it yourself?

We'll connect your stack and build your first 5 tiles for you. Pro Consulting — one seat per industry per chapter.
