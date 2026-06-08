---
name: deploy-safely
description: Use whenever pushing code changes to the live server — enforces the backup-before-change, tests-on-local-only, and never-destructive-on-prod discipline.
---

## When to use this skill

Use this skill any time you are about to push code to the live server, run a database migration, or make any change that affects what's running in production. "Production" means the real server with the owner's real data. There are no exceptions.

This skill also sets up the nightly automated backup. That setup step is required — not optional — and belongs in Week 2.

---

## The rule to state before any deploy

Tell the owner:

> "Before we send anything to the live server, we follow three rules without exception: back up the database first, run tests on a local copy only, and never run a destructive command on live data without your explicit approval of the exact command. These rules exist because we've seen what happens when they're skipped. It takes an extra two minutes. It's worth it every time."

---

## The deploy sequence (follow this every time)

### Step 1 — Take a database backup

Before any deploy or schema change, run a `pg_dump` of the production database:

```bash
ssh -p 2222 deploy@<server-ip> \
  "pg_dump -U appuser -d appdb > /home/deploy/backups/$(date +%Y%m%d_%H%M%S)_pre_deploy.sql"
```

Confirm the file was created:

```bash
ssh -p 2222 deploy@<server-ip> "ls -lh /home/deploy/backups/ | tail -5"
```

You should see a file with today's timestamp. If the backup directory doesn't exist yet:

```bash
ssh -p 2222 deploy@<server-ip> "mkdir -p /home/deploy/backups"
```

Tell the owner:

> "Database backed up. If anything goes wrong with this deploy, we can restore to exactly where you were 30 seconds ago."

### Step 2 — Run tests locally (never against prod)

Tests run against a local or throwaway database. Never against the production database. This is a hard rule.

On your local machine:

```bash
DATABASE_URL=postgresql://localhost/appdb_test npm test
```

Or however your test suite is configured — the point is `DATABASE_URL` must point to a local test database, not the production server.

If the tests fail, stop. Do not deploy. Fix the failing tests first. A deploy must pass tests before it goes live.

Tell the owner:

> "Tests passed on a local copy of the database. Nothing ran against your live data."

If tests fail:

> "A test failed — I'm not deploying this yet. Let me look at what broke and fix it. Your live site is untouched."

### Step 3 — Deploy

With backup confirmed and tests green, push to the server:

```bash
git push origin main
```

If you have a CI/CD pipeline (set up in Week 2), the pipeline will deploy automatically after the push. If deploying manually, SSH in and pull:

```bash
ssh -p 2222 deploy@<server-ip> "cd /opt/app && git pull && npm install --production && pm2 restart app"
```

### Step 4 — Verify the deploy

Hit the live URL and confirm the app loads. Run a quick smoke check — log in if there's auth, check the main dashboard, confirm no obvious errors.

```bash
curl -s -o /dev/null -w "%{http_code}" https://<your-domain>
```

A `200` means the server responded. If you get a `500` or the site is broken, go straight to Step 5.

### Step 5 — Rollback if anything is wrong

If the deploy broke something, roll back immediately:

```bash
ssh -p 2222 deploy@<server-ip> "cd /opt/app && git checkout HEAD~1 && pm2 restart app"
```

If a schema migration caused a problem, restore the database backup:

```bash
ssh -p 2222 deploy@<server-ip> \
  "psql -U appuser -d appdb < /home/deploy/backups/<the_backup_file>.sql"
```

Tell the owner:

> "Something broke. I've rolled back to the previous version — your site is back to normal. Let me look at what went wrong before we try again."

---

## Setting up the nightly automated backup (required, Week 2)

This is not optional. Run this once during Week 2 setup.

SSH into the server and create the backup script:

```bash
ssh -p 2222 deploy@<server-ip>
mkdir -p /home/deploy/backups
nano /home/deploy/backup.sh
```

Paste this into the file:

```bash
#!/bin/bash
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR=/home/deploy/backups
DB_USER=appuser
DB_NAME=appdb

pg_dump -U $DB_USER $DB_NAME > $BACKUP_DIR/${TIMESTAMP}_nightly.sql

# Keep only the last 14 backups
ls -t $BACKUP_DIR/*_nightly.sql | tail -n +15 | xargs -r rm
```

Make it executable and schedule it:

```bash
chmod +x /home/deploy/backup.sh
crontab -e
```

Add this line to run the backup every night at 2 AM server time:

```
0 2 * * * /home/deploy/backup.sh >> /home/deploy/backups/backup.log 2>&1
```

Save and exit. Verify the cron job is registered:

```bash
crontab -l
```

Test the script runs without errors:

```bash
/home/deploy/backup.sh
ls -lh /home/deploy/backups/
```

Tell the owner:

> "Your database now backs itself up automatically every night and keeps the last two weeks of copies. You can restore to any night in that window if something ever goes wrong. This is your safety net — it runs whether we remember to set it up before a deploy or not."

---

## Hard rules for destructive commands

A "destructive command" is any of the following:

- `DROP TABLE`, `DROP DATABASE`, `TRUNCATE`
- `DELETE FROM` without a `WHERE` clause (or without first checking the row count)
- `rm -rf` on any directory on the server
- Any migration that removes or renames columns

Before running any of these against the live database or server, you must:

1. Confirm a backup exists from the last 10 minutes (take one fresh if not)
2. State the exact command to the owner in plain English: what it does, how many rows it affects, what cannot be undone
3. Wait for the owner to type an explicit yes

Say it like this:

> "I need to run a destructive command. Here's what it does: [plain English — e.g., 'this deletes all 47 rows in the jobs table from before 2024 — they cannot be recovered after this']. I just took a fresh backup. Should I run it? Type 'yes' to confirm."

Do not run the command until you receive that confirmation.

---

## Common mistakes

**Running `pg_dump` to the wrong place.** Make sure the backup lands in `/home/deploy/backups/` with a timestamp. A backup overwritten by a later command is not a backup.

**Pointing tests at prod.** Check your `.env` or test config before running the test suite. If `DATABASE_URL` points at the live server, stop and fix it. Tests that mutate data will break prod.

**Deploying without checking test results.** "I'll run tests after" is not safe. Tests come before the deploy, every time.

**Skipping the rollback check.** After every deploy, verify the live URL responds correctly. If something is wrong, you want to know within 60 seconds, not the next morning.

---

## The win

When a deploy completes cleanly — backup taken, tests green, deploy shipped, live URL verified — tell the owner:

> "Deploy done. Your backup is saved, tests passed, the new version is live, and the site looks healthy. If we ever need to undo this, we have everything we need to do it in under five minutes."
