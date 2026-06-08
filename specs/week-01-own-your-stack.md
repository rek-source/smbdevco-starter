# Week 1 — Own Your Stack: Your Domain & Your Server

**Hub:** domain
**The win (by end of week):** `<yourname>data.com` resolves to a server you can SSH into. Your domain points at your IP and you can log in as root and see your own command prompt.
**What this is (plain):** By the end of this week you own two things: a web address (a domain) and a small computer on the internet (a server). You buy them yourself, you hold the keys, and nobody can shut them off or raise the price on you.
**Why it matters (the pain):** Right now your customer list, your invoices, and your job history live inside someone else's software. They raised the price last year and you paid it. If they lock you out tomorrow, or go out of business, or change their export rules, your data is gone and there's nothing you can do. You don't own the thing your business runs on — you rent it.

---

## What we're building

Every other week in this program builds on top of one thing: a place that belongs to you. A dashboard you own. A database you own. AI tools that read YOUR data, sitting on YOUR machine.

You can't build any of that on rented land. So before we connect a single number or run any AI, we put a foundation under you that nobody else holds the keys to.

You are going to buy a web address, turn on a small computer on the internet, point the address at that computer, and log into it. The agent walks you through every step. You do not need to know how to code.

**What is DNS?** Computers find each other by number (an IP address like `172.105.40.12`), not by name. DNS is the internet's phone book — it maps your domain name to that number. When you "add an A record," you are writing your entry in that phone book.

**What is a VPS?** A server that stays on all the time and lives in a data center. You're not buying a physical box — you're renting a small slice of a big one for about $6/month. That's the entire bill for the computer your business will run on.

**Why a separate `<name>data.com`?** We never touch your real marketing website's DNS. A separate domain means you can experiment freely with zero risk to the site customers already visit.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **Buy your `<name>data.com` domain** — Owner action. Pick a simple name like `valleyplumbingdata.com` and register it at any registrar (Namecheap, Cloudflare, or GoDaddy) for about $12/year. Skip all upsells — you need only the domain itself. Privacy protection is fine to keep; ignore the website-builder and email bundles. *(No proof required — agent confirms verbally.)*

2. **Create your VPS (a Linode/Akamai node)** — Owner action (account creation + payment). Sign up at Linode (Akamai) and create the smallest ~$6/month node. Choose a nearby region. When it's running, copy its public IP address — that number is what goes in the phone book. *(No proof required — agent notes the IP.)*

3. **Point your A and www records at your server's IP** — Agent-guided, owner clicks. In your registrar's DNS settings, add two A records: one with host `@` and one with host `www`, both pointing at your server's public IP address (numbers and dots only — not a web link, not a domain name). Save them. The phone book takes a few minutes to update everywhere — that is normal. **Proof required: screenshot of the two saved A records.**

4. **SSH in as root** — Agent runs the command, owner confirms the prompt. Set a strong root password when you create the node and save it in your password manager immediately. Then: open a terminal (the black window where you type commands) and run `ssh root@<your-server-ip>`, accept the first-time connection prompt, and enter the password. When you see the server's command prompt, you're in. **Proof required: screenshot of your logged-in server prompt.**

5. **Immediately run the `harden-your-server` skill** — Agent-driven, owner approves each action. The moment you can reach the box, hand off to the `harden-your-server` skill. It creates a sudo user, disables root login, moves SSH off port 22, enables `fail2ban`, and confirms Postgres/Redis are not publicly bound. Do not build anything on an unhardened box. *(Hardening is its own skill — follow that skill's proof steps.)*

6. **Configure DNS (if not already done)** — Use the `configure-dns` skill. If you completed step 3 above, the skill will verify resolution. If you need to walk through a specific registrar, that skill has the click-by-click guide. *(Follow that skill's proof steps.)*

7. **Save all credentials** — Owner action. Save your domain registrar login, Linode login, and (temporary) root password together in your password manager. The agent will never need the root password again after hardening creates the sudo user.

---

## How it fits their stack

- **If they already use a tool (BYO):** Already own a domain and a registrar you like (GoDaddy, Namecheap, Cloudflare)? Keep it. You have two clean options: (1) Register just the new `<yourname>data.com` at your existing registrar and add the two A records there, or (2) add the A and www records pointing at your new server's IP at your current registrar. If you use Cloudflare, add the records there and set them to "DNS only" (grey cloud) for this first connection. Your main marketing website stays exactly where it is and is never touched.
- **If they're going native (own Postgres):** Register a brand-new `<yourname>data.com` (about $12/year) at any registrar — Namecheap and Cloudflare are clean and cheap. Then spin up the smallest ~$6/month Linode node, copy its public IP, and add the two A records (`@` and `www`) pointing at that IP. Set your root password, SSH in once to confirm, then immediately harden. This is the path the agent walks you through live.

---

## The AI superpower

You are not doing this alone, and you do not need to memorize a single command. The agent acts like a patient engineer sitting next to you.

Instead of googling "how do I add an A record in GoDaddy" and wading through ten forum posts, you ask in plain English:

- "I just bought a domain at GoDaddy and my server's IP is `172.105.40.12`. Walk me through adding the A and www records, click by click."
- "I typed `ssh root@172.105.40.12` and got an error that says 'connection refused' — what does that mean and what do I check?"
- "Explain what just happened in that last step like I've never used a terminal before."

The agent answers in your language, at your pace, and never gets impatient. It can read the error on your screen and tell you the fix. The point of owning your stack is that you're in control — and AI is what makes being in control actually doable for a busy owner who has a business to run.

---

## Safety rails for this week

These are not suggestions — they are standing rules the agent follows:

- **Private SSH key stays in `~/.ssh` — never in `.env`, never in the repo, never shared.** When setting up SSH, the agent creates the keypair on your machine. The private key never leaves `~/.ssh`. The public key (the `.pub` one) is what goes on the server and in GitHub.
- **Harden the box before building anything on it.** The very first action after your first successful SSH login is the `harden-your-server` skill. An unhardened public-facing server with a root password is an open door. The agent will not skip this step.
- **The root password is temporary.** After hardening creates a sudo user with key-only access, root login is disabled. Save the root password at creation time in your password manager, but expect it to be the last time you use it.
- **Never point your existing business website's DNS at the new server.** That's why we buy a separate `<yourname>data.com`. Your current marketing site is never touched.
- **Secrets never get committed.** `.env`, passwords, and keys are git-ignored. If you ever see a secret in a file that could be committed, the agent stops and moves it to `.env`.
- **Confirm before anything destructive or anything that spends money.** The agent states plainly what it's about to do, waits for your yes, then acts.

---

## Don't want to build it yourself?

Our Pro Consulting tier stands the entire stack up for you — domain, server, DNS, and the deployed dashboard — and hands you the keys with the passwords saved in your password manager. One seat per industry per chapter.
