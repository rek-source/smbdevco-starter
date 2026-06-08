---
name: configure-dns
description: Use when the owner needs to point their <name>data.com domain at their VPS — adding A records at their registrar and verifying the domain resolves correctly.
---

## When to use this skill

Use this skill during onboarding, right after the owner has bought their domain and the VPS is running. The domain won't load anything until DNS is pointed at the right IP address — that's what we're fixing here. This usually takes 15 minutes of actual work, then a few minutes of waiting.

---

## Before you start

Tell the owner:

> "We're going to tell your domain registrar — that's the company where you bought your domain name — where your server lives. Think of it like updating your address in a phonebook. Once this is done, anyone who types your domain into a browser will be sent to your server. You'll need to have two things open: this window, and your registrar's website logged in. What company did you buy your domain from?"

Identify which registrar they used. The three most common are:

- **Namecheap** — login at namecheap.com → Domain List → click Manage → Advanced DNS tab
- **Cloudflare** — login at dash.cloudflare.com → click the domain → DNS → Records
- **GoDaddy** — login at godaddy.com → My Products → DNS → Manage Zones

If they used a different registrar, ask them to navigate to wherever DNS records are managed — it's usually labeled "DNS," "Name Servers," or "Zone Editor."

---

## What you need from the owner before touching anything

1. Their domain name (e.g., `millerplumbingdata.com`)
2. Their VPS public IP address — a number that looks like `192.0.2.100`

Ask:

> "What is your server's IP address? It will be on the Linode or DigitalOcean dashboard, probably labeled something like 'IPv4 address.' It's a set of four numbers separated by dots."

Confirm the IP looks right before proceeding. A URL like `https://linode.com/...` is not an IP address — it needs to be the raw numbers.

---

## Steps

### Step 1 — Open the DNS records panel

Walk them to the right screen for their registrar (see above). Once they're there, say:

> "You should see a list of DNS records, or a button to add one. Tell me what you see and I'll tell you exactly what to click."

### Step 2 — Add the first A record (the root domain)

Tell the owner:

> "We're going to add an A record. An A record is how the phonebook entry works — 'A' stands for address. Click 'Add Record' (or the + button). Fill it in like this:
>
> - Type: **A**
> - Host (or Name): **@** (just the at-sign — that stands for your root domain, like millerplumbingdata.com itself)
> - Value (or Points to): **[their IP address]**
> - TTL: **Automatic** or **300** if they make you pick a number
>
> Then click Save."

Wait for them to confirm it's saved.

### Step 3 — Add the second A record (www)

Tell the owner:

> "Now we add one more, almost identical. This one covers 'www.millerplumbingdata.com' — so it works with or without the 'www' in front.
>
> - Type: **A**
> - Host (or Name): **www**
> - Value (or Points to): **[same IP address]**
> - TTL: **Automatic** or **300**
>
> Click Save again."

### Step 4 — Screenshot the saved records

Ask them to take a screenshot of the DNS records panel showing both new A records. This is their proof and their reference if anything ever needs to be re-entered.

### Step 5 — Wait, then verify

Tell the owner:

> "DNS changes take a few minutes to spread across the internet — sometimes up to 30 minutes, rarely longer. Let's check in a minute or two."

Run this command yourself (fill in their actual domain):

```
dig +short millerplumbingdata.com A
dig +short www.millerplumbingdata.com A
```

If `dig` isn't available on their machine, use:

```
nslookup millerplumbingdata.com
```

Or tell them to open a new browser tab and try:

```
ping millerplumbingdata.com
```

The goal: the output should show their VPS IP address. When it does, say:

> "Your domain is now pointing at your server. That's DNS done — and it's pointing at a server YOU own. Let's move on."

---

## Common mistakes

**Pasting a URL instead of the IP.** The most frequent error. If they paste `https://cloud.linode.com/linodes/12345678` or anything with letters and slashes, stop them. The value field needs the raw IP number only: four groups of numbers, like `172.233.18.4`.

**Editing an existing record instead of adding a new one.** Some registrars have a default A record pointing somewhere generic. If one already exists for `@` or `www`, they should edit it rather than add a duplicate.

**Checking too fast.** If `dig` returns nothing or the wrong IP, it hasn't propagated yet. Wait 5 minutes and try again. Don't change the records — they're correct, the internet just hasn't caught up yet.

**Wrong registrar.** Occasionally owners have their domain at one company but their nameservers pointed at another (common with Cloudflare as a DNS proxy in front of GoDaddy). If the records look right but nothing propagates, check whether the registrar's nameserver settings point somewhere else.

---

## The win

When `dig` shows your server's IP for both `@` and `www`, say:

> "Done. Anyone who types your domain into a browser will now reach your server. You own the address and the destination — no SaaS company can take that from you. Next up: we harden the server before we build anything on it."

Proceed to the `harden-your-server` skill.
