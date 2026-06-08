# Data You Should Own

## The question to ask yourself

If the vendor shut off your account tomorrow morning — or tripled your price — what data would you lose access to? That's the data you don't actually own.

This worksheet is your inventory. Go through the list, fill in where each piece of data lives today, and decide whether it's in your hands or theirs. You'll use this in **Week 3 (connect-your-data)** to figure out what to pull into your own Postgres database first.

**The rule:** If you can't export it as a plain file (CSV, PDF, JSON), you don't own it.

---

## Your data inventory

| Data | Where it lives today | Can you export it? (Y / N / Partial) | Is it in YOUR Postgres yet? (Y / N) |
|---|---|---|---|
| Customer / contact list | | | |
| Customer email addresses | | | |
| Customer phone numbers | | | |
| Job or work order history | | | |
| Invoice history (all time) | | | |
| Payments received | | | |
| Accounts receivable / who owes you | | | |
| Estimates / proposals sent | | | |
| Lead source (how each customer found you) | | | |
| Sales pipeline / deal stages | | | |
| Employee or subcontractor records | | | |
| Job photos and documents | | | |
| Product or service price list | | | |
| Vendor / supplier contacts | | | |
| Purchase orders or bills | | | |
| Online reviews (Google, Yelp, etc.) | | | |
| Email thread history with customers | | | |
| Scheduling / calendar data | | | |
| Warranty or service agreement records | | | |
| Marketing list (newsletter subscribers) | | | |

---

## What to do with this list

1. Any row where the answer to "Can you export it?" is **N** — that's a risk. Mark it and decide whether that vendor relationship is worth it.
2. Any row where you answered **Y** to export but **N** to Postgres — that's your Week 3 work list. Your agent will help you pull those files in and load them.
3. Data that's already in Postgres: your agent can start answering questions about it immediately.

---

**The principle:** If you can't export it, you don't own it. You're renting access to your own business's history.
