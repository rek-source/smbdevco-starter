# Week 7 — AI Proposal & Estimate Generator: Quote on the Spot, Win More Jobs

**Hub:** dashboard
**The win (by end of week):** You generated at least one real estimate from a photo and/or a dictated scope, and it was accurate enough to send.
**What this is (plain):** An AI Proposal Generator is a tool where you snap a picture of the job (or just talk into your phone describing it), and the AI writes the whole estimate for you — labor, materials, options — using your own prices. Then you eyeball it, tweak a line or two, and send it for signature before you've even left the driveway.
**Why it matters (the pain):** A customer asks for a quote. You take some notes, drive back to the office, and tell yourself you'll write it up tonight. Two days later you finally send it — and they already hired the contractor who handed them a number on the spot. You didn't lose because your price was wrong. You lost because you were slow.

---

## What we're building

Weeks 1-6 built the thing this week stands on. You own a server (Week 2), you own a dashboard (Week 3), and you wired your real business data into it (Weeks 4-6). Now we put the first true AI *system* on top of that owned stack — one that makes you money the same day you turn it on.

Here is the whole point. The business that quotes first usually wins. Not the cheapest — the *fastest*. When you can hand someone a real, accurate, signable number while you're still standing in their kitchen, you stop competing on price and start competing on speed, and speed is a fight you'll win against almost everyone in your market.

**The three moving parts:**

| Part | What it does | Where it lives |
|---|---|---|
| **Your pricing data** | The labor rates and material costs the AI quotes against | Structured table on the server *you* own |
| **The intake** | Photo (vision/OCR) and/or dictated scope (transcription) | Your phone → your dashboard |
| **The estimate engine** | A prompt that turns photo + scope + pricing into a structured quote | Your Claude API key, your server |

Nothing here lives in someone else's SaaS. The pricing is yours, the intake hits your dashboard, and the AI call goes out on your own API key. That's the difference between renting an estimator and owning one.

**Step 1 — Assemble your pricing as structured data.**

The AI is only as good as the prices you give it. Before any photo or any prompt, you build one clean, structured source of truth for what you charge. Two simple tables.

**Labor rates:**

| task | unit | rate | notes |
|---|---|---|---|
| Demo (tile/floor) | sq ft | 3.50 | includes haul-away |
| Tile install | sq ft | 12.00 | standard layout |
| Tile install (intricate) | sq ft | 18.00 | herringbone, mosaic |
| Plumbing rough-in | fixture | 250.00 | per fixture |
| Painting (interior) | sq ft | 2.25 | two coats |

**Material costs:**

| material | unit | cost | notes |
|---|---|---|---|
| Porcelain tile (standard) | sq ft | 4.20 | builder grade |
| Porcelain tile (premium) | sq ft | 9.50 | large format |
| Thinset + grout | sq ft | 0.85 | coverage estimate |
| Vanity (24in) | each | 320.00 | mid-range |

Keep it in a CSV or a table in your own Postgres (Week 3). Add a markup column if you mark materials up. This is the asset. The AI reads it; it does not invent it.

"Tile is about twelve bucks a foot" lives in your head and dies with you. A table with `task`, `unit`, and `rate` columns is something a machine can quote against, line by line, every time, identically.

**Step 2 — Wire the intake (photo + voice).**

There are two ways the scope gets into the tool. Most owners use both. On the dashboard you own, there is an upload button (photo) and a record button (voice). The photo goes to the model as an image; the audio gets transcribed first, then the text goes to the model. You're not buying a separate "estimate app" — you're adding two inputs to the dashboard you already control.

**Step 3 — The prompt that turns it into an estimate.**

You feed the AI three things — the photo, the scope text, and your pricing tables — and ask for a structured estimate back:

```
You are estimating a job for {business_name}, a {business_type} business.

INPUTS:
- Photo: [attached image of the job]
- Scope (dictated by the owner): {transcribed_scope}
- Labor rates: {labor_rate_table}
- Material costs: {material_cost_table}

PRODUCE a structured estimate:
1. Read the photo and the scope. List the work to be done.
2. For each line, pick the matching labor task and material from the
   tables. Use ONLY rates and costs from those tables.
3. Calculate quantity x rate for labor and quantity x cost for materials.
4. Group into: Labor, Materials, and Add-ons (optional upgrades).
5. Offer 2-3 tiers (Good / Better / Best) where it makes sense.
6. Show a subtotal, your standard markup, and a total per tier.
7. Flag anything you are unsure about as "NEEDS OWNER REVIEW".

RULES:
- Never invent a price. If a task isn't in my tables, flag it.
- Round quantities up to the nearest whole unit.
- Keep the language plain enough to send to a customer.
```

"Never invent a price" forces the AI to quote from your numbers, not a guess off the internet. "Flag anything you're unsure about" turns the AI into a careful estimator who raises a hand instead of bluffing.

**A worked example:**

Owner dictates: *"Master bathroom. About sixty square feet of floor. Tear out the old tile, put down premium large-format porcelain. Replace the vanity with a 24-inch. Re-plumb the one sink. Customer wants it to look high-end."*

Photo: a picture of the bathroom showing the old tile and the existing vanity.

What the AI assembles from the pricing tables:

| Line | Qty | Unit | Rate/Cost | Amount |
|---|---|---|---|---|
| Demo (tile/floor) | 60 | sq ft | 3.50 | 210.00 |
| Tile install | 60 | sq ft | 12.00 | 720.00 |
| Plumbing rough-in | 1 | fixture | 250.00 | 250.00 |
| **Labor subtotal** | | | | **1,180.00** |
| Premium porcelain tile | 60 | sq ft | 9.50 | 570.00 |
| Thinset + grout | 60 | sq ft | 0.85 | 51.00 |
| Vanity (24in) | 1 | each | 320.00 | 320.00 |
| **Materials subtotal** | | | | **941.00** |

**Add-on (NEEDS OWNER REVIEW):** customer said "high-end" — consider intricate layout at 18.00/sq ft instead of standard install, +360.00.

The AI grouped the work, pulled every number from the owner's own tables, did the math, and flagged the one judgment call for a human. That flagged line is exactly where you, the owner, earn your margin.

**Step 4 — Adjust line items, then e-sign and send.**

The AI's draft is a draft. Before it goes out, every line is editable on your dashboard — bump a quantity, swap standard tile for premium, change the markup. The total recalculates. Then generate a clean PDF or web quote and send it for signature. The customer signs on their phone; you get notified. The whole loop — photo or voice in, reviewed estimate signed and sent out — happens before you leave the customer's house.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **Assemble your pricing as structured data** — Owner provides the numbers, agent structures them. Build two clean tables: a labor-rate table (`task`, `unit`, `rate`) and a material-cost table (`material`, `unit`, `cost`). Store them in a CSV or your own Postgres. Add a markup column if you mark materials up. This is the single source of truth the AI quotes against — it does not invent prices. *(No proof required — agent confirms both tables are readable by the server.)*

2. **Wire the intake (photo upload + voice recorder)** — Agent adds inputs to your dashboard, owner tests them. Add two inputs to your dashboard: a photo upload (sent to the model as an image for vision/OCR) and a voice recorder (transcribed to text, then fed as the scope). Snap a test photo of a job and dictate a test scope. Confirm both reach the model cleanly. *(No proof required — agent confirms both inputs work.)*

3. **Generate one real estimate from a photo and scope** — Agent runs the engine, owner reviews the output. Run a real job through the engine: feed the photo, the dictated scope, and your two pricing tables into the prompt. Confirm the output is structured (labor, materials, add-ons, tiers, totals), every number traces back to your tables, and unsure items are flagged for owner review. **Proof required: screenshot or copy of the generated estimate, showing real line items from your pricing tables.**

4. **Add adjust-line-items and e-sign/send** — Agent wires editable lines and the send flow, owner tests a live send. Make every line in the generated estimate editable on your dashboard (quantity, material, markup, tier), with totals recalculating live. Wire e-sign: generate a clean PDF or web quote and send it for signature. Before going live, set a dollar threshold above which a human must review before send. *(No proof required — agent confirms edits recalculate and the send flow works.)*

---

## How it fits their stack

- **If they already use a tool (BYO):** Keep your current CRM or proposal tool (HubSpot, Jobber, GHL, PandaDoc). Build the generator on your owned stack to produce the estimate, then push the finished line items into your existing tool via its API so the quote and e-sign live where your team already works. Your pricing data and the AI call stay on your server; only the final estimate object syncs out. You need a read/write API key from your proposal tool (Settings → API or Integrations) for this sync step only.
- **If they're going native (own Postgres):** Store every generated estimate in your own Postgres: an `estimates` table (customer, line items as JSON, totals, status, signed_at). Render the quote and collect the signature straight from your dashboard. No external proposal SaaS in the loop: photo/voice in, signed PDF out, all on your domain.

---

## The AI superpower

The magic is the combination, not the AI alone. Vision lets the model see the job from a photo. Transcription lets it hear the scope in your words. And your own pricing tables tell it exactly what to charge. Bolt those three together and you get an estimator that quotes like you do — because it's using your eyes, your words, and your numbers.

A generic AI would guess "tile is around $10-15 a foot." Your AI says "$12.00/sq ft standard, $18.00 intricate" — because that's what's in your table. The output reads like you sat down and wrote it, because every number in it is yours.

**Advanced version (later):** wire the generator to the customer history you've been building since Week 1. Now the AI reads who it's quoting — a repeat customer who's spent $40K with you over five years versus a brand-new lead from Google — and tunes the quote accordingly: loyalty framing and a fair number for the regular, a sharper competitive number for the cold lead. The pricing tables set the floor; the customer history sets the strategy. That second layer is only possible because you own the data it reads.

---

## Safety rails for this week

- **Never invent a price.** The AI quotes only from your own pricing tables. If a task isn't in the tables, the output must flag it as "NEEDS OWNER REVIEW" — not fill in a guess from the internet. The agent enforces this in the prompt and will not send an estimate with an unreviewed gap.
- **The owner reviews before it goes out.** The AI's draft is a draft. Every line gets a human glance before it leaves your dashboard. For estimates above your dollar threshold, this review is mandatory — the system holds and flags you. The cost of one bad five-figure quote dwarfs the time it takes to glance at it.
- **Your API key is yours — it never leaves your server.** The Claude API key lives in `.env` on your server. It is not in front-end code, not committed to the repo, not shared with anyone. Calls go out from your server, billed to you, with no third party in the loop.
- **Keep your pricing tables current.** Material costs move. Set a recurring reminder — quarterly at minimum — to refresh your labor and material tables. Stale prices mean every estimate is quietly losing money.
- **Confirm before a high-dollar send.** Set a dollar threshold of your own. Above it, the estimate always waits for you to review and approve. The agent will not auto-send past that threshold.
- **Back up before you change.** Before any schema change, the agent takes a `pg_dump`.

---

## Don't want to build it yourself?

Pro Consulting will take your pricing, structure it into clean labor and material tables, wire the photo and voice intake, tune the prompt to your business until the quotes sound like you, and connect e-sign — then hand you the keys. One seat per industry per chapter.
