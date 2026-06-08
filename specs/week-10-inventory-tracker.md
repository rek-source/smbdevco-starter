# Week 10 — Inventory Tracker: Always Know What's on the Shelf

**Evergreen system (Systems Library)**
**The win (by end of week):** Every shelved item has a SKU, a barcode label, an on-hand count, and a reorder point — and you can pull a reorder report in under a minute without leaving your desk.
**What this is (plain):** An Inventory Tracker is a list of everything you keep on hand, with a count that goes down when something leaves and up when something arrives — and a barcode on each item so a phone scan does the counting for you.
**Why it matters (the pain):** You told a customer "yes, we have four in stock" — then found one. Someone took the last case and nobody wrote it down. You over-ordered the thing you already had a pallet of, and ran out of the thing you forgot to reorder. That's an inventory problem.

---

## What we're building

Stock you can't see is stock you can't sell. An inventory tracker turns "I think we have some" into a number you trust — and a history of who moved what, when.

You don't need a warehouse-management mainframe. You need three things: a list of items, a count that changes when items move, and a scan that makes updating the count take one second instead of a clipboard trip.

The four fields that matter for every item:

| Field | What it is | Why it matters |
|---|---|---|
| `sku` | A short, stable code you assign | The item's identity. "Blue widget, large" is not a SKU; `WID-BLU-L` is. |
| `name` | Human-readable description | What your team calls it out loud. |
| `on_hand` | Current count | The whole point. Goes up on receive, down on checkout. |
| `reorder_point` | The count that triggers "buy more" | When `on_hand` hits this, you reorder before you run out. |

Two events change a count — keep them separate and logged:

1. **Receive** — stock arrives. Scan, enter quantity, `on_hand` goes up.
2. **Checkout** — stock leaves (sold, used on a job, sent to a truck). Scan, enter quantity, `on_hand` goes down — and you record who and why.

The checkout history is the part most shops skip and most regret. "Where did the last three go?" is only answerable if every checkout wrote down a name and a reason.

The payoff is a reorder report: one list that answers "what do I buy this week?" Anything where `on_hand <= reorder_point` shows up. No walking the aisles, no guessing.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **List every item and assign a SKU** — Owner walks, agent records. Walk the shelves once. Give each distinct item a short, stable SKU code (format suggestion: `CATEGORY-COLOR-SIZE`, e.g. `WID-BLU-L`). Write the name and a starting on-hand count next to each. The agent creates the item list in a spreadsheet or directly in the `items` table if you're going native. *(No proof required — agent records the decision.)*

2. **Set a reorder point for every item** — Owner decides, agent sets. For every SKU, decide the count at which you'd reorder before running out. A rough guess is fine — you'll tune it from real usage later. The agent enters these into the item list. If you're connecting a BYO tool (Square, Shopify, QuickBooks Commerce), the agent locates the low-stock alert threshold in settings. Use the `connect-a-data-source` skill if you're pulling existing item data from a tool you already run. *(No proof required — agent confirms all items have a reorder point.)*

3. **Print and stick barcode labels** — Agent generates, owner sticks. The agent generates a barcode image for each SKU (the barcode is just your SKU printed as a scannable label) and outputs a print-ready sheet. Print them, cut them, and stick one on every shelf or bin. Test that a phone barcode-scanner app reads each label back to the correct SKU. **Proof required: photo of one labeled shelf or bin with a scan test confirmed.**

4. **Log one full week of scan-in / scan-out with a name on every checkout** — Agent builds the form, owner uses it. The agent sets up a phone-friendly web form (or points you to your BYO tool's scan flow) that records each arrival and departure with who did it and why. Run it for one real week. At week's end, run the reorder report — every item where `on_hand <= reorder_point` should appear. **Proof required: screenshot of the reorder report showing at least one item's live count.**

---

## How it fits their stack

- **If they already use a tool (BYO):** Square, Shopify, QuickBooks Commerce, and Jobber all carry inventory data already. Turn on low-stock alerts and the built-in barcode scan. Then export the item list so the count is yours and not trapped in one vendor. The agent connects the export read-only using the `connect-a-data-source` skill and surfaces it on your dashboard.
- **If they're going native (own Postgres):** The agent builds two tables: `items` (sku, name, on_hand, reorder_point) and `movements` (sku, qty, direction, person, reason, timestamp). `on_hand` is computed as a sum of movements — no field to get out of sync. A phone web form that scans a barcode and POSTs a movement is the whole app. You own every row.

---

## The AI superpower

Once your counts and checkout history live in your own data, the agent can answer questions a clipboard never could:

- "Which items hit their reorder point this week and how many should I buy based on the last 90 days of checkouts?"
- "Which SKUs haven't moved in six months?" (dead stock you can clear)
- "Who checked out the last of SKU WID-BLU-L and when?"

The AI reads your real movement history, so it can spot the slow seasonal creep that drains cash — items quietly overstocked, items quietly running dry — and draft the purchase order before you'd have noticed.

---

## Safety rails for this system

- **Never run a destructive command against the live database without a backup.** Before adding the `items` or `movements` tables, the agent takes a `pg_dump`. This is not negotiable.
- **Data stays in your Postgres.** The movements table is your audit trail. It does not get synced to a third-party service without your explicit approval.
- **Read-only connector for BYO.** If connecting Square or Shopify to pull item data, the agent generates a read-only API key only. It will not accept a full-access key for a read task.
- **Tests run against a local database, never production.** If the agent writes or tests the movements form, it does so against a local or Docker instance first.
- **Never hard-code an inventory count.** A dashboard tile showing "47 units" must come from a live query against the movements sum — not a typed number. A static value is not inventory data.
- **Back up before schema changes.** Any `ALTER TABLE` or new index runs after a fresh `pg_dump`.

---

## Don't want to build it yourself?

Pro Consulting can stand up your own barcode tracker on your server in a day — labels printed, mobile scan flow live, reorder report wired to email. You own the data and the hardware; we do the build.
