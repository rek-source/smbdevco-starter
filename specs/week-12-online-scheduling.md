# Week 12 — Online Scheduling: Let Customers Book Themselves

**Evergreen system (Systems Library)**
**The win (by end of week):** A live booking page on your site offers only honorable slots and writes confirmed bookings straight into your job calendar, with an automatic confirmation and a 24-hour reminder. Measure: first self-serve booking received.
**What this is (plain):** Online Scheduling is a page where a customer picks an open time and books it themselves — no phone tag — and it lands on your calendar instantly so you never double-book.
**Why it matters (the pain):** Half your missed business happens after hours, when someone wanted to book at 9pm and you weren't there to answer. The other half is phone tag: three voicemails to find one time that works. Every game of phone tag is a customer who might just call the next guy.

---

## What we're building

The customer who's ready to book is ready now — often after hours, often on their phone. If booking means calling during your business hours and hoping you pick up, you lose the ones who'd rather not call at all. Self-serve scheduling captures that intent the moment it exists.

The trick that separates a real system from a glorified contact form: it only ever offers slots you can actually work, and the booking lands directly on the calendar your crew already runs on.

Availability is a calculation, not a guess. Real available slots are your open hours minus what's already taken minus the gaps you need:

| Ingredient | Example |
|---|---|
| Business hours | Mon-Fri, 8am-4pm |
| Existing jobs | Pulled live from your job calendar |
| Job duration | A 30-minute consult vs. a half-day install |
| Buffer / travel time | 30 minutes between jobs so you're not booked back-to-back across town |
| Lead time | No same-hour bookings; require, say, 4 hours' notice |

The page does this math and shows only what's truly bookable. Never offer a slot you can't honor.

Bookings must land where your crew already looks — your job calendar — not a separate scheduling silo nobody checks. When a slot fills there, it disappears from the booking page automatically. One source of truth.

The two things that happen automatically the moment a booking lands:

1. **Instant confirmation** — email or text with date, time, address, and what to expect.
2. **24-hour reminder** — a nudge the day before (and optionally a morning-of text).

No-shows are mostly forgotten appointments. The reminder is the cheapest no-show insurance you'll buy.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **Define your bookable services and their durations** — Owner decides, agent records. List which services customers can self-book and how long each takes, including travel/setup time. Decide which jobs still need a phone conversation first — complex quotes, multi-day projects, jobs that vary by site. Only well-defined, time-bounded services belong on the self-book page. *(No proof required — agent records the decision.)*

2. **Set your availability rules** — Owner decides, agent encodes. Write down: business hours (day/time ranges), buffer time between jobs (e.g. 30 minutes for travel), and minimum lead time before a slot can be booked (e.g. 4 hours' notice). These rules are what prevent double-bookings and back-to-back problems. The agent encodes them in your scheduling config or table. *(No proof required — agent confirms the rules are saved.)*

3. **Connect the booking page to your real job calendar** — Agent wires it, owner tests. This is the critical step. If you're on a BYO scheduling tool (Calendly, Acuity, Square Appointments, your CRM's module), the agent connects it to your real job calendar, sets the buffer and lead-time rules, and verifies that a slot booked on the page disappears from the page immediately. If you're going native, the agent builds the slots endpoint (computing availability from hours, jobs table, durations, and buffers) and the booking POST that writes directly to your job calendar. Use the `connect-a-data-source` skill to pull the existing calendar data if it lives in a tool you already run. **Proof required: screenshot of the live booking page showing real available slots that reflect what's already on the calendar.**

4. **Turn on confirmation and 24-hour reminder, then test a live booking end-to-end** — Agent sets up sends, owner books a test slot. The agent wires the instant confirmation (SMS or email) and the day-before reminder. Owner books a test slot using their own phone or email address — go all the way through: pick a service, pick a slot, submit. Verify the booking appears on the crew's job calendar, the confirmation message arrives immediately, and the reminder is queued for 24 hours before the slot. Then cancel the test booking. **Proof required: screenshot of the test booking on the job calendar and the confirmation message received.**

---

## How it fits their stack

- **If they already use a tool (BYO):** Calendly, Acuity, Square Appointments, or your CRM's booking module can read your calendar and send confirmations today. The agent connects it to your real job calendar and sets buffer and lead-time rules so it only offers honorable slots. The agent does not wire a scheduler that doesn't read from the live calendar.
- **If they're going native (own Postgres):** The agent builds a slots endpoint that computes availability from your hours config, your jobs table, service durations, and buffer rules. A booking POST writes directly to the job calendar and enqueues a confirmation and reminder through your transactional sending provider. Hosting it yourself means no per-seat fee and the calendar is your data.

---

## The AI superpower

With availability and jobs in your own data, the agent can do more than show open times:

- Suggest the slot that minimizes drive time given the day's existing jobs and addresses.
- Draft the confirmation and reminder copy in your voice, tuned to the specific service booked.
- Flag patterns: "Friday afternoons book out two weeks ahead — consider adding capacity or raising the price."

The scheduling math stays deterministic and trustworthy. The AI handles the judgment around it.

---

## Safety rails for this system

- **Never offer a slot that isn't backed by the live calendar.** A static list of "available times" that doesn't read real jobs is not a scheduling system — it's a double-booking machine. The agent will not build a booking page that doesn't read from the actual calendar.
- **Bookings write to one calendar only.** There should be exactly one place where jobs live. If a booking tool writes to a separate silo, the agent synchronizes it back to the primary calendar before going live.
- **Confirmation and reminder credentials stay in `.env`.** Twilio or email-sending keys are never committed to git.
- **Test with your own contact info, never a real customer's.** Every end-to-end test uses a phone number and email address you own. Do not send test messages to customers.
- **Cancel test bookings before calling the build done.** A test slot left on the calendar is a slot your crew might try to honor. Clean it up before marking the step complete.
- **Never grant the scheduling tool write access to anything beyond the job calendar.** If a BYO tool asks for broad calendar permissions, scope it to the specific calendar used for jobs only.

---

## Don't want to build it yourself?

Pro Consulting builds a branded booking page on your domain, wired to your existing calendar with travel-time buffers and automated reminders. You own the page, the data, and the customer relationship.
