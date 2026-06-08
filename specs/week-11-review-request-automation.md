# Week 11 — Review Request Automation: Ask Happy Customers at the Right Moment

**Evergreen system (Systems Library)**
**The win (by end of week):** A review request fires automatically within two hours of every completed job, with a thumbs-up / thumbs-down gate in front of the public link. Measure: review requests sent this week vs. last month.
**What this is (plain):** Review Request Automation is a message that sends itself right after you finish a job, asking the customer to leave you a Google review — with a one-tap link so they actually do it.
**Why it matters (the pain):** You do great work, but your Google profile has six reviews and your competitor has ninety. Not because they're better — because they ask every time and you ask when you remember, which is almost never. The reviews you've earned are invisible because nobody wrote them down.

---

## What we're building

Online reviews are the single cheapest source of trust a local business has, and you've already earned most of the reviews you'll never get — because you didn't ask, or you asked at the wrong time, or you asked in a way that was too much work to act on.

This system fixes all three: it asks every time, at the peak moment (job just completed), and it makes saying yes a single tap.

The timing window is short:

| When you ask | Result |
|---|---|
| Right at completion (0-2 hours) | Highest response — experience is fresh and positive |
| Same day | Strong |
| Next day | Acceptable |
| 3+ days later | Sharp drop-off |
| "When I remember" | Effectively never |

The trigger is job status = complete. The instant that flips, the clock starts.

There is one protective layer in front of the public link — the friendly filter:

1. First message asks a simple question: "How did we do — thumbs up or thumbs down?"
2. **Thumbs up** → send the public Google review link.
3. **Thumbs down** → route straight to you privately so you can make it right before it becomes a public 1-star.

This isn't gaming the system. It's catching problems before the customer is angry and public, and steering genuinely happy people to the place that helps you most.

A good request message is short and personal:

> Hi {first_name}, thanks for letting us {job_type} today. If we earned it, a quick Google review helps a local business like ours a ton — it takes 20 seconds: {review_link}

No paragraphs. No "we value your feedback." One ask, one link.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **Get your direct Google review link** — Owner retrieves, agent tests it. From your Google Business Profile dashboard, find and copy the "write a review" short link. The agent tests it on a phone to confirm it opens straight to the star picker — not your homepage, not a search result. **Proof required: the agent confirms the link resolves to the review form and saves it to your `.env` or dashboard settings.**

2. **Write the request message and the thumbs-up / thumbs-down gate** — Agent drafts, owner approves. The agent drafts the short, personal SMS or email using your business name and a `{first_name}` / `{job_type}` template. It also writes the "how did we do?" gate message — the one that splits happy customers toward the link and unhappy ones toward a private reply to you. Owner reads both and approves the copy before anything goes live. *(No proof required — owner approval is the gate.)*

3. **Tie the send to your job-complete trigger** — Agent wires it, owner confirms with a test job. If you're on a BYO platform (Jobber, Housecall Pro, ServiceTitan), the agent locates the "job complete" automation and connects the send there. If you're going native, the agent adds a webhook on your Job Hub that fires when status changes to `complete`, calls your sending provider (Twilio for SMS or your transactional email provider), and logs the send, the thumbs-up/down response, and the timestamp in your own database. The agent runs a test job through end-to-end and shows you the message arrived. **Proof required: screenshot of the test message received on a real phone or inbox, and the log entry in your database or CRM.**

4. **Run it live on this week's completed jobs and check the response** — Agent monitors, owner reviews. Let the automation run for one real week against real completed jobs. At the end of the week, the agent pulls the log: requests sent, thumbs-up responses, thumbs-down responses, and Google links clicked. Verify that any thumbs-down replies reached you privately and did not generate a public link. *(No proof required — agent delivers the weekly summary.)*

---

## How it fits their stack

- **If they already use a tool (BYO):** Jobber, Housecall Pro, ServiceTitan, and most field-service CRMs have a built-in "job complete → request review" automation. The agent turns it on, points it at your Google review link, and enables the satisfaction gate if the platform offers one. If the platform doesn't have a gate, the agent adds a simple redirect layer in front of the public link.
- **If they're going native (own Postgres):** The agent adds a webhook on the Job Hub that fires when status flips to `complete`. A small worker sends the SMS or email via Twilio or your transactional email provider, then logs the send, the gate response, and the timestamp in a `review_requests` table in your own database. Every touchpoint stays in your stack.

---

## The AI superpower

With the customer and job data in your own stack, the agent can make each request sound hand-written instead of canned:

- Draft a request that references the actual job ("the water-heater swap") and the tech's name.
- Auto-draft a warm, specific reply to every public review you receive, ready for you to approve and post.
- Summarize the week's thumbs-down replies into a short "what went wrong" list so problems surface as patterns, not one-offs.

The AI personalizes from real job details — which is exactly why the Customer and Job hubs came first.

---

## Safety rails for this system

- **Never send without the thumbs-up / thumbs-down gate.** A direct public link fired at every customer is the system that creates the 1-star you were trying to avoid. The gate is not optional.
- **One message per completed job — no duplicates.** The agent checks the `review_requests` log before each send. If a request already went out for this job, it does not send again.
- **No automated posting to Google.** The agent can draft a reply to a review, but it never posts to Google on your behalf without you reading and approving the exact text first.
- **Thumbs-down replies go to you, not to a queue.** An unhappy customer's reply must reach a human (you) immediately — not sit in an automated sequence.
- **Never commit the sending API key.** Twilio, SendGrid, or equivalent credentials live in `.env` only, and `.env` is git-ignored.
- **Test against a real phone number you own before going live.** Never test by sending to a real customer. Use your own number for every end-to-end check.

---

## Don't want to build it yourself?

Pro Consulting wires your completion event to an SMS/email sender with the happy-path filter built in, hosted on your server. You keep the review history and the customer list.
