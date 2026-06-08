---
name: connect-a-data-source
description: Use when a week's spec needs real business data flowing into the owner's dashboard. Covers two paths — connecting an existing tool (QuickBooks, Jobber, a CRM) read-only via its API, or modeling the data natively in the owner's Postgres when they have no tool or want full ownership.
---

## When to use this skill

Any time a week spec says "connect your [tool]" or "get your [data] into the dashboard." Weeks 3 through 8 each pull in at least one data source. Use this skill each time.

If the owner has an existing tool (QuickBooks, Xero, Jobber, ServiceTitan, Monday, a CRM), use **Path A** to connect it read-only.

If they have no tool for that data type, or they want to own the data completely and not depend on any external service, use **Path B** to model it directly in their Postgres.

---

## Before you start

Ask the owner:

> "For [this type of data — invoices, jobs, leads, etc.], do you already track it somewhere? A piece of software, a spreadsheet, anything? Or is this something we're building fresh?"

If they have a tool, confirm they have login credentials for it and can access the API settings or developer section. If they are not sure whether their plan supports API access, you will look that up together.

Tell them:

> "We're going to connect that tool to your own database — read-only. That means we pull data from it into your system. We never write back to it, never change anything in it, and we can disconnect any time. Your data ends up in a place you own regardless of what happens to the subscription."

---

## The rails (non-negotiable for both paths)

State these plainly before you run anything:

- **Read-only against the source.** Never write back to an external tool via its API. Never.
- **Secrets in `.env` only.** API keys, OAuth tokens, connection strings — all go in `.env`, which is git-ignored. If you see one in a file that would be committed, stop and move it.
- **Postgres binds to localhost.** Confirm `listen_addresses = 'localhost'` in `postgresql.conf`. The database is never publicly exposed.
- **Incremental sync with a cursor.** Never pull the full dataset on every run. Track the last-synced record by timestamp or ID and pull only what's new.
- **Confirm before the first pull.** Show the owner exactly what data will be pulled and where it will land. Wait for a yes.

---

## Path A — Connect an existing tool

### Step 1 — Identify the API

Look up the tool's API documentation. The three most common:

- **QuickBooks Online:** `developer.intuit.com` → OAuth 2.0, endpoints for invoices, customers, payments
- **Xero:** `developer.xero.com` → OAuth 2.0, same shape
- **Jobber:** `developer.getjobber.com` → GraphQL API, OAuth 2.0
- **ServiceTitan:** `developer.servicetitan.io` → REST, API key + tenant ID
- **Monday.com:** `developer.monday.com` → GraphQL, personal API token

For any other tool, search "[tool name] API documentation" and look for the authentication method and rate limits before proceeding.

### Step 2 — Get credentials

Walk the owner to the right settings screen. For most tools it is under Settings → Integrations or Settings → Developer.

Tell them:

> "We're going to create an API key or connect an app — this is like giving our system a read-only badge that lets it pull your data. I'll tell you exactly what to click. You'll paste the key into a file on your computer that never gets shared."

Once they have the key or complete the OAuth flow, store it immediately:

```
# .env — append these lines
DATASOURCE_NAME=quickbooks          # or jobber, xero, etc.
DATASOURCE_CLIENT_ID=paste_here
DATASOURCE_CLIENT_SECRET=paste_here
DATASOURCE_REFRESH_TOKEN=paste_here  # if OAuth
DATASOURCE_TENANT_ID=paste_here      # if required
```

### Step 3 — Write the sync script

Create `scripts/sync-[datasource].js` (or `.py` if the stack uses Python). The script must:

1. Load credentials from `.env` — never hard-code them
2. Read the last sync cursor from `sync_cursors` table in Postgres
3. Call the API for records newer than the cursor
4. Map the response to the owner's canonical schema (see Step 4)
5. Upsert into Postgres
6. Update the cursor to the latest record's timestamp or ID

### Step 4 — Map to the canonical schema

The owner's Postgres uses a consistent schema regardless of which tool the data came from. Map the source fields to it:

```sql
-- Money data lands in:
invoices(id, external_id, customer_id, amount, status, issued_at, due_at, paid_at, source)
customers(id, external_id, name, email, phone, source)
payments(id, invoice_id, amount, paid_at, method, source)

-- Jobs/work data lands in:
jobs(id, external_id, customer_id, title, status, estimated_value, created_at, updated_at, source)

-- Leads land in:
leads(id, external_id, name, email, phone, source, status, created_at)
```

The `source` column records where the data came from (e.g., `'quickbooks'`, `'jobber'`). That way you can always tell what's what.

### Step 5 — Schedule the sync

Add a cron entry to pull on a schedule. Every 15 minutes is fine for most sources; check the API's rate limit first.

```
# crontab -e
*/15 * * * * /usr/bin/node /opt/yourbiz/scripts/sync-quickbooks.js >> /var/log/sync-quickbooks.log 2>&1
```

---

## Path B — Model it natively in Postgres

Use this path when the owner has no external tool, or when they want to own the data end-to-end with no dependency on a subscription.

### Step 1 — Design the table

Ask the owner what they track for this data type. For invoices, for example:

> "Tell me what information you record when you invoice someone — customer name, job, amount, when it's due, whether they've paid. I'll build the table to match how you actually work."

Draft the `CREATE TABLE` statement, show it to them, and confirm before running it.

### Step 2 — Create the table

```sql
-- Example: run in psql against the owner's database
CREATE TABLE invoices (
  id          SERIAL PRIMARY KEY,
  customer_id INT REFERENCES customers(id),
  amount      NUMERIC(10,2) NOT NULL,
  status      TEXT NOT NULL DEFAULT 'unpaid',
  issued_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  due_at      TIMESTAMPTZ,
  paid_at     TIMESTAMPTZ,
  notes       TEXT,
  source      TEXT DEFAULT 'native'
);
```

Show the owner the table was created:

```sql
\d invoices
```

### Step 3 — Load any existing data

If they have records in a spreadsheet or somewhere else, import them. Export to CSV, review the CSV together, then load it:

```
\copy invoices (customer_id, amount, status, issued_at, due_at) FROM 'import.csv' CSV HEADER;
```

Always preview the first 5 rows before loading the full file. Confirm the count after.

---

## The proof

For both paths, the session is not done until you show one real row from their business sitting in their own Postgres:

```sql
SELECT * FROM invoices ORDER BY issued_at DESC LIMIT 1;
```

Show the owner the output and say:

> "That row came from [QuickBooks / your spreadsheet / whatever the source was]. It now lives in your database, on your server, and it belongs to you. Every time that sync runs, more of your data moves here."

---

## The win

When the first real row is confirmed, say:

> "Your [invoices / jobs / leads] are now in your own database. The dashboard can read from here, the business brain can answer questions from here, and you are not dependent on [the tool] for access to your own records. Let's wire it into the dashboard."

Continue to the week's spec.
