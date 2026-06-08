# Week 15 — Seasonal Campaign Engine: Plan the Year, Send to the Right People

**Evergreen system (Systems Library)**
**The win (by end of week):** A written annual campaign map exists, and the next upcoming seasonal campaign is built, segmented, and scheduled to a matched audience rather than the whole list. Measure: first segmented seasonal send scheduled in advance.
**What this is (plain):** A Seasonal Campaign Engine is a calendar of the offers you send at predictable times of year — plus the rule for who gets each one — so the right message goes to the right customers without you starting from scratch every season.
**Why it matters (the pain):** Every spring you suddenly realize you should be promoting the spring thing, throw together a blast in an afternoon, send it to your entire list, and annoy the half it doesn't apply to. Next season, you do it again from zero. No plan, no targeting, all scramble.

---

## What we're building

Your business has a rhythm — busy seasons, slow seasons, predictable moments when a specific offer lands. Yet most owners treat each season like a surprise, scrambling a last-minute blast to the whole list. That wastes the timing advantage and trains customers to tune you out by sending them offers that don't apply.

This system fixes both halves: plan the year's campaigns once so timing is deliberate, and segment the list so each send reaches only the people it fits.

The annual map, laid out once:

| Season / moment | Example offer | Who it's for |
|---|---|---|
| Pre-spring | Tune-up / inspection special | Customers due for service |
| Summer peak | Capacity-stretching upsell | Recent and active customers |
| Fall prep | Winterization package | Customers with relevant equipment/property |
| Holiday | Gift / referral promo | Best customers and their networks |
| Slow stretch | Win-back or fill-the-gap offer | Quiet or price-sensitive segments |

Built once, this map turns "what should we send?" into "it's that time — the plan already exists."

Segment so the message fits. The whole-list blast is the enemy. Segment on what you already track:

- **Service/product history** — only pitch the furnace tune-up to people with a furnace.
- **Location** — a regional offer goes to that region only.
- **Status / recency** — active vs. dormant get different messages.
- **Value tier** — your VIPs get the early or richer offer.

A smaller, well-matched send beats a giant mismatched one on every measure that matters.

Decide the send date and work backward: offer locked, segment pulled, copy ready, scheduled a week ahead — not thrown together the morning the season arrives. The point of a calendar is to never be late.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **Map the year's seasonal moments and offers** — Owner leads, agent records and formats. Sit with the owner and list every predictable seasonal push your business has: pre-spring, back-to-school, the holiday rush, the summer slow, the annual inspection window — whatever fits your industry. For each one, write the offer and roughly when it should send. The agent formats this into a written annual campaign map saved to your project (a table or a small `campaigns` table in your Postgres if you're going native). This document is the thing that replaces starting from scratch next year. **Proof required: the written annual campaign map with at least four seasonal moments defined, saved and visible.**

2. **Define the audience segment for each campaign** — Owner writes the rules, agent encodes them. For every campaign on the map, write the rule that defines who it fits. Examples: "customers who had a furnace service in the last 3 years and haven't booked a tune-up this fall" or "customers in the north region, active in the last 12 months." No campaign on the map gets sent to "everyone." The agent encodes each segment rule as a named query against your customer data or as a saved segment in your BYO email tool, using the `connect-a-data-source` skill if customer history lives in a platform you already run. *(No proof required — agent confirms each campaign has a segment rule attached.)*

3. **Build and schedule the next upcoming campaign** — Agent builds, owner approves. Take the next seasonal moment on the calendar. The agent runs the segment query and shows you the audience count and a sample of who's in it. The agent drafts the campaign copy in your voice. Owner reads the audience, reads the copy, and approves both. The agent schedules the send a minimum of one week before the campaign date. No sends without owner approval of the exact audience and exact copy. **Proof required: screenshot of the scheduled campaign in your sending tool or scheduled job, showing audience count, send date, and subject/message visible.**

4. **Send to the matched segment and record what worked** — Agent sends and logs, owner reviews results. The scheduled campaign goes to its segment. After the send, the agent pulls open rate, reply rate, or response count (whatever your platform surfaces) broken down by segment. The agent writes a one-paragraph summary: which segment, which offer, what the response was. This note goes into the annual campaign map so next year's version of this campaign starts smarter. *(No proof required — agent delivers the post-send summary.)*

---

## How it fits their stack

- **If they already use a tool (BYO):** Mailchimp, Klaviyo, Constant Contact, or your CRM's email tool already do segments and scheduled sends. The agent builds saved segments from your purchase/location/service-history data inside the tool you already pay for, and schedules the campaigns directly on the annual map's dates. The `connect-a-data-source` skill pulls the relevant customer fields read-only to build accurate segments.
- **If they're going native (own Postgres):** The agent stores the campaign calendar and segment definitions in your own database. A query builds each audience from your customer data at send time (so the list is always fresh, not a stale export). A scheduled job hands the list and copy to your sending provider. The segments, the history, and the results all stay yours.

---

## The AI superpower

With customer history and segments in your own data, the agent turns a plan into ready-to-send campaigns:

- "Build this fall's winterization segment: customers with the relevant equipment who haven't bought a winter service in 12 months."
- Draft the campaign copy tuned to each segment — VIPs, dormant, region — in your voice.
- After a send, summarize what worked: which segment and offer pulled best, so next year's map starts smarter.

The AI personalizes from real history, so each seasonal push gets sharper every cycle instead of starting from zero.

---

## Safety rails for this system

- **No campaign sends without owner approval of the exact audience and exact copy.** The agent builds and schedules; it does not fire a send without you reading both. This rule applies every time, not just the first time.
- **Every send is segmented — no whole-list blasts.** If the segment query returns "all customers," the agent stops and asks you to narrow it. The whole-list blast is the anti-pattern this system exists to fix.
- **Sending credentials stay in `.env`.** Mailchimp, Klaviyo, or equivalent API keys are never committed to git.
- **Read-only connector for customer data.** If the agent pulls customer history from a BYO CRM to build segments, it uses a read-only key. The campaign engine reads; it does not write back to your CRM.
- **Unsubscribes are honored.** Before any scheduled send, the agent confirms that the sending platform is honoring unsubscribes from your list. It will not send to anyone who has opted out.
- **Test the scheduled send with a seed address before it goes to customers.** Add your own email or phone to the scheduled send as a seed recipient and verify the message arrives correctly before the real send fires. The agent does this as a default step.

---

## Don't want to build it yourself?

Pro Consulting builds your annual campaign calendar, encodes the segment rules against your customer data, and wires scheduled sends on your stack. You own the calendar, the segments, and the results.
