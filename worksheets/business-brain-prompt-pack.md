# Business Brain Prompt Pack

## Before you use these

These prompts run on **your data** through **your Claude key** via the `ask-your-business-brain` skill. Your agent does not invent numbers. Every answer it gives traces back to records in your own Postgres database. If the data isn't there yet, it will tell you that — not make something up.

You'll use this pack starting in **Week 9 (your-business-brain)**. You can run any prompt by pasting it into your agent and saying "run this against my data."

---

## Money

> "Which customers have an outstanding balance, listed oldest invoice first? Show me the customer name, invoice date, and amount owed."

> "What is my total accounts receivable right now? Break it down: current (under 30 days), 30–60 days, 60–90 days, and over 90 days."

> "Which three customers have paid me the most over the past 12 months?"

> "What did I invoice this month compared to the same month last year?"

> "Which invoices have been open for more than 45 days with no payment activity?"

---

## Jobs and Operations

> "Which jobs have been sitting in the same status for the longest time? List them with the job name, current status, and how many days since the last update."

> "How many jobs are currently open, and what is their total estimated value?"

> "Which jobs are scheduled for this week? List them in order with the customer name and job address."

> "Which job types (by category or service line) take the longest to complete on average?"

> "Are there any jobs where the actual cost has come in higher than the estimate? Show me by how much."

---

## Sales and Marketing

> "Which lead source — referral, Google, Yelp, door hanger, etc. — has produced the most closed jobs over the past year? Show me job count and total revenue by source."

> "What is my average job value by lead source?"

> "Which estimates from the last 60 days have not yet been accepted or declined? List them with the customer name and dollar amount."

> "What is my close rate (estimates sent vs. jobs won) for the past 6 months?"

> "Which customers haven't had any activity in over 12 months? They may be worth a follow-up."

---

## The Monday Briefing

> "Draft my Monday morning briefing. Include: current cash position, total accounts receivable with aging, any invoices overdue by more than 30 days, jobs scheduled this week, and any jobs that have been stuck without an update for more than 7 days. Plain language, short."

> "Give me a one-paragraph summary of where the business stands right now — money coming in, money owed to me, and work in progress."

---

## Inbox and Customer Service

> "Triage my unread customer emails. For each one, summarize what they're asking, what the right next action is, and draft a short reply for my approval. Don't send anything — just draft."

> "Are there any customers who have sent more than one unanswered message in the last week?"

> "Which customer complaints or service issues are currently open and unresolved?"

---

## A note on accuracy

Your agent answers from what's in your database. If a number looks off, the first question to ask is: is that data loaded and current? Garbage in, garbage out — but if the data is clean, these answers are as accurate as your records.
