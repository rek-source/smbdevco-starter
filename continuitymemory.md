# Continuity Memory

> This is where your AI assistant remembers the durable facts about **your** business — the things that stay true across sessions so you never have to repeat yourself. Your assistant fills this in as it learns. You can read it and correct anything that's wrong.

---

## How the assistant should use this file (instructions to the agent)

Record only **durable** facts — things true next month, not just today. Update an existing line rather than adding a duplicate. Convert relative dates to absolute. Don't store secrets here (those go in `.env`). When something turns out to be wrong, fix it. Read this file at the start of work so you have the owner's context.

---

## The business
- **Business name:** <fill in>
- **What they do / trade:** <e.g. residential plumbing>
- **Where:** <city / service area>
- **Roughly how big:** <e.g. owner + 3 techs>

## The owned stack
- **Domain:** <name>data.com (registrar: <fill in>)
- **Server:** Linode VPS, IP <fill in>, region <fill in>
- **Code repo:** <fill in>
- **Database:** their own Postgres on the server
- **AI key:** the owner's own key, stored in `.env` (never written here)

## Their existing tools (data sources we may read from)
- **Accounting:** <QuickBooks / Xero / none — going native>
- **Jobs / CRM:** <Jobber / Monday / ServiceTitan / none — going native>
- **Other:** <fill in>

## Preferences & decisions
- <e.g. "Owner wants invoiced revenue, not collected, on the finance tab.">
- <e.g. "Do-it-with-me, not done-for-you — wants to learn it.">

## Things to watch
- <e.g. "AR is the pain — chasing overdue invoices by hand today.">
