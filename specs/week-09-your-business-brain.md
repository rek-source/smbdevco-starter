# Week 9 — Your Business Brain

**Hub:** brain
**The win (by end of week):** You asked your brain one real business question and got a correct answer drawn from your live data.
**What this is (plain):** Your Business Brain is one place you can talk to your whole business. It reads everything you've connected over the last eight weeks — your dashboards, your receipts, your fuel, your daily reports — and answers your questions in plain English. You type a question the way you'd ask a sharp employee, and it answers using your real numbers.
**Why it matters (the pain):** Right now the answer to almost any real question — "are we wasting money on something?", "how many times did we run back to the store today?", "which job has been stuck the longest?" — is scattered across nine different tools and the inside of your own head. To answer one question you open QuickBooks, then your job board, then a shoebox of receipts, then you text your foreman. By the time you've gathered it, the day's gone. The answer existed the whole time. It was just never in one place you could ask.

---

## What we're building

For eight weeks you built the parts. This week you connect them into something that thinks.

Look back at what you now own:

- **Week 1** — a domain and a server you hold the keys to.
- **Week 2** — a workshop where a push of a button deploys to your own domain.
- **Week 3** — your first live tile, the proof that real numbers flow onto a screen you own.
- **Weeks 4–6** — three command centers: finance (revenue, AR aging, cash), ops (jobs and orders, stale-work alerts), and sales & marketing (pipeline, lead source, conversion).
- **Weeks 7–8** — AI that turns a photo and a voice note into a signable estimate, and an AI sequencer that chases your open quotes and overdue invoices in your own voice.

Every one of those is a source of truth you own. Finance knows the money. Ops knows the work. Sales knows the pipeline. Your receipts know what you spent. Your fuel logs know where the trucks went. Your daily reports know what actually happened on site.

But a person still has to walk from room to room and carry the answer in their head. **Your Business Brain is the person who has already read every room.** It points one AI at every owned source at once, so you can ask your business a question and get an answer drawn from all of it — not one panel at a time.

**How it works.** When you ask a question, three things happen: (1) the brain figures out which sources hold the answer — a "wasting money" question reaches into receipts, fuel, and finance; a "stuck job" question reaches into ops and daily reports; (2) it pulls the relevant live numbers from those owned sources; (3) it writes the answer in your business's language, citing the numbers it used.

**Fine-tuned for your business** means two concrete things. First, a system prompt that knows who you are: your trade, your terms, what a "job" means to you, what "wasting money" looks like in your world (for a remodeler: same-day store runs and idle truck time; for a bait shop: spoiled inventory). Second, your own data as the context — the brain answers from your live sources, not from the internet. It cannot tell you the industry average; it tells you your number.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **Point the brain at all your data sources** — Agent configures access, owner reviews the list. List every owned source from the last eight weeks: your finance, ops, and sales command centers (Weeks 4–6), plus receipts, fuel logs, daily reports, and your schedule. Give the brain READ-ONLY access to each — whether the source is a connected CRM/accounting feed (BYO) or a table in your own Postgres (native). The agent confirms the brain can reach every source and that each one is current. Read-only only — the brain observes, it never edits. *(No proof required — agent lists confirmed sources.)*

2. **Wire the natural-language Q&A interface** — Agent builds the interface and writes the system prompt with owner input. Stand up the question box on the dashboard you own: a plain-English question in, a plain-English answer out. The agent writes the system prompt that briefs the brain on your business — your trade, what a "job" means, what your statuses mean, what "wasting money" looks like in your world. The brain should figure out which sources a question touches, pull the live numbers, and answer in your business's language, citing the numbers it used. Use the `ask-your-business-brain` skill for this step — it has the wiring instructions and the system-prompt scaffold. Also open `worksheets/business-brain-prompt-pack.md` — that worksheet has copy-paste prompts calibrated for trades and home-services businesses that you can drop straight into the first session. *(No proof required — agent confirms the interface loads.)*

3. **Ask one real business question and get a correct answer over live data** — Owner asks, agent verifies the answer traces to real data. Pick ONE real question you already know the rough answer to — "how many same-day store trips did we make this week?", "which job has been stuck the longest?", "where are we wasting money?" Ask it. Confirm the brain's answer is drawn from your live sources and that you can trace it to real numbers you can verify by hand. A correct, source-grounded answer to one real question is the win. If the brain cannot answer because a source isn't connected or isn't current, that is the right answer — fix the source, not the prompt. **Proof required: screenshot of the question, the answer, and the source numbers the brain cited.**

4. **Schedule a weekly AI briefing** — Agent wires the cron job, owner approves the format. Set the brain to read every source early Monday and email you one short briefing before you open a single text: the state of the business, what needs attention (stuck jobs, slow payers, cost lines that moved, avoidable trips), and the single highest-leverage thing to do today. Keep it to 150–200 words, plain text, written like a note from a sharp operations manager. The agent confirms the first briefing arrives with accurate, source-grounded numbers. *(No proof required — agent confirms the first scheduled run.)*

---

## How it fits their stack

- **If they already use a tool (BYO):** Point the brain at the CRM and accounting tools you already connected read-only in earlier weeks, plus your native data. Give it read access to your HubSpot/GoHighLevel pipeline, your QuickBooks Online/Xero finance feed, and the receipts, fuel, and daily-report tables living in your own database. The brain reads from wherever each source already lives — you don't move anything. Read-only at every source; the brain never writes back.
- **If they're going native (own Postgres):** Everything already lives in your own Postgres — point the brain at it. The finance, ops, and sales panels you built in Weeks 4–6, plus your receipts, fuel, and daily-report tables, are all in the database on the server you own. Give the brain a read-only connection to that database and a system prompt describing your business. No external keys, nothing leaves your server — sources, aggregation, and brain all on hardware you hold the keys to.

---

## The AI superpower

The Q&A box answers what you ask. The real superpower is the brain noticing what you *didn't* ask.

**Anomaly detection.** Once the brain has a few weeks of history across your sources, schedule it to compare this week to your normal and flag what's off:

- "Your supply-house trip count is running double your usual this week — the fuel and labor on the extra runs is real money."
- "A job has sat In Progress with no daily-report activity for 11 days; that's well past your average and it's not invoiced."
- "Cash collected this month is tracking behind the same week last month, and the gap lines up with two large invoices that aged past terms."

**The Monday-morning briefing.** Every Monday at 6 AM the brain reads all sources — finance, ops, sales, receipts, fuel, daily reports, schedule — and emails you one short note: the state of the business, what needs attention, and the single highest-leverage thing to do today. Drawn from every source you own, written in your business's language, delivered before you open a text.

These are the insights that used to require hiring someone to watch the numbers. With your owned stack and a weekly prompt, the watching is a system you own.

The `ask-your-business-brain` skill handles the wiring. The `worksheets/business-brain-prompt-pack.md` worksheet has the copy-paste prompt library — start there before writing custom prompts from scratch.

---

## Safety rails for this week

- **The brain reads only — it never writes.** Every connection to every source is read-only. A brain that can change your invoices or job statuses is a liability, not an asset. The agent will not wire write access at any source. This is the same rule as Week 3, applied to every source at once.
- **Never invent numbers — every answer must trace to real data.** If you ask the brain a question and it cannot trace the answer to a connected source, the correct response is "I don't have that data connected" — not a guess. Insist the brain cite the numbers behind its answers. "You're paying slow" is an opinion; "two customers averaging 41 days against 15-day terms" is a fact you can verify. If you can't trace it to a source, don't act on it.
- **Keep sources fresh — stale data gives stale answers with today's confidence.** The same refresh discipline from Week 3 applies to every source the brain reads. If a panel stops updating, the brain quietly goes blind to it. The agent monitors freshness and flags any source that hasn't updated on schedule.
- **Never expose the database to the public internet.** Postgres stays bound to localhost. The brain accesses it through the application layer on the same server — not through an open port.
- **Your Claude API key is yours — it runs on your own machine over your own data.** The system prompt and your business data are never sent to a third party beyond the model inference call itself. The owner holds the key; the agent helps rotate it if it's ever exposed.
- **Ask one question first — trust is earned one correct answer at a time.** Pick a question you already know the rough answer to. If the brain is right, trust grows. If it's wrong, fix the source or the system prompt before asking anything you'd act on.

---

## Don't want to build it yourself?

We'll build and fine-tune your brain on every source you own — connect each panel, receipts, fuel, and daily reports, write the system prompt for your trade, and stand up the Monday briefing. Pro Consulting — one seat per industry per chapter.
