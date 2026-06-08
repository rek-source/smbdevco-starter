# Week 2 — Your AI Workshop & First Deploy

**Hub:** server
**The win (by end of week):** A push to GitHub auto-deploys to your domain on green tests, and your dashboard shell is live.
**What this is (plain):** Last week you bought your land (your domain) and put up an empty building (your server). This week you set up your workshop. You install an AI engineer that lives in your computer, you give it a safe place to keep your work (GitHub), and you build a wire so that every time the work passes its tests, it automatically appears at your domain — no FTP, no dragging files, no guesswork about whether it's broken.
**Why it matters (the pain):** You hired a web guy once. He built something nice, then disappeared, and now nobody can change a single word without paying someone or breaking it. Or you've been the web guy yourself — editing live on the server at 11pm, refreshing, seeing the old version, and finally realizing the whole site is down. That's what owning a deploy pipeline fixes: changes are safe, tested, and reversible, and they're yours.

---

## What we're building

Last week you did the scary part: you bought `<name>data.com`, pointed DNS at a server, hardened the box, and proved you hold the keys. Right now that server is an empty building. Nothing at your domain yet.

This week you move in. By the end of this session you will have:

1. The **Claude Code CLI installed on your own computer** — an AI engineer that can read and edit your files, run commands, and build alongside you.
2. A **GitHub repo** — the safe, versioned home for your code so nothing is ever "lost" and every change is reversible.
3. A **local Docker build** — you can test the whole dashboard on your laptop before anything touches the live site.
4. An **auto-deploy script** that ships your work to your domain the moment it passes its tests.
5. A **live dashboard shell** at your domain — the ops / finance / marketing / sales layout, real, on the internet, owned by you.

This is the most technical week of the whole nine. After this, the remaining weeks are mostly "add one more tile."

**What is Docker?** A tool that lets you run the exact same setup on your laptop that runs on your server — same versions, same database, same everything — so "it worked on my machine" actually means something. Local Docker is your rehearsal stage. The live domain is opening night. You never debug on opening night.

**What is GitHub?** The safe-deposit box for your code. Every version of every file, forever, with the ability to undo any change. A *commit* is a labeled snapshot. A *push* sends your commits up to GitHub. The auto-deploy script watches for a successful push and ships the new code to your server.

---

## Steps (the agent works these WITH the owner, one at a time, proof after each)

1. **Install the Claude Code CLI and authorize it** — Agent-guided, owner clicks through the installer and browser auth. Install Node.js (LTS) from nodejs.org — normal click-through installer. Then open your terminal (the black window where you type commands) and run `npm install -g @anthropic-ai/claude-code`. Type `claude` to launch it and complete the browser authorization that links it to your Anthropic account. **Proof required: screenshot of `claude` running in your terminal after authorizing.**

2. **Create your GitHub repo and SSH key** — Agent builds the keypair and walks owner through one paste into GitHub. Create a new GitHub repository for your dashboard (e.g. `yourbusiness-dashboard`). The agent generates an SSH key pair; paste the public key into GitHub → Settings → SSH and GPG Keys. Confirm you can push to the repo without a password prompt. *(The private key stays in `~/.ssh` — see safety rails below. No proof required — agent confirms push works.)*

3. **Build and test locally in Docker** — Agent runs, owner watches. Pull the dashboard template (or your migrated project), run `docker compose up`, and open it at `http://localhost:3000` on your laptop. Run the test suite and confirm it is green. This is your private rehearsal stage — nothing here is public yet. *(No proof required — agent confirms green output.)*

4. **Wire the green-test → auto-deploy script** — Agent writes and installs the script on the server from Week 1. With the agent, install the auto-deploy script on your server so a successful GitHub push triggers tests, and only on green does the server pull and restart. Confirm the pipeline blocks deploys when tests fail and ships when they pass. Use the `deploy-safely` skill for this step — it enforces the backup-before-change and never-destructive-on-prod rails automatically. *(No proof required — agent confirms pipeline blocks a forced failure.)*

5. **Your dashboard shell goes live at your domain** — Agent pushes, owner hard-refreshes to confirm. Push the standardized ops/finance/marketing/sales dashboard shell through your new pipeline and confirm it loads at your domain over the public internet. Hard-refresh (`Ctrl+Shift+R` / `Cmd+Shift+R`) to clear your browser's cached copy. Tiles can be empty placeholders — the frame is the win. **Proof required: screenshot of the live shell loading at your domain.**

---

## How it fits their stack

- **If they already use a tool (BYO):** Migrating off Netlify, Supabase, or Vercel? Do this in order. (1) **Image your database first** — take a full backup/dump of your existing data before you touch anything; this is your insurance, and it's the step people skip right before they lose everything. (2) **Clone the project and strip the old host references** — remove Netlify/Vercel build configs and Supabase connection strings; the agent can scan the repo and find them all. (3) **Re-point to your owned server** — swap the database URL and host settings to the VPS from Week 1, redeploy through your own pipeline, and verify the data restored cleanly before you shut the old host off. Never delete the old host until the new one is proven live.
- **If they're going native (own Postgres):** Start clean from the SMB Dev Co dashboard template. The agent clones the template into your new GitHub repo, runs it locally in Docker to confirm it's green, then wires the auto-deploy and ships the empty ops/finance/marketing/sales shell to your domain. Nothing to migrate, no legacy host to fight — the fastest path to a live, owned dashboard.

---

## The AI superpower

The Claude Code CLI is not a chatbot you copy-paste from. It is an engineer that lives in your project. It reads your files, writes the code, runs the tests, fixes what's red, sets up the GitHub repo and SSH keys, writes the Docker config, and wires the auto-deploy script — while you watch and approve. You describe what you want in plain English; it does the typing.

**Continuity — the Captain's Log.** A normal chat forgets everything when you close it. Claude Code keeps a running memory of your project — what you built, what broke, what you decided and why — so when you sit back down next week, it already knows your stack. You are not re-explaining your business every session. That continuity is what makes it a partner across the whole nine-week build instead of a tool you re-train every morning.

---

## Safety rails for this week

- **Private SSH key stays in `~/.ssh` — never in `.env`, never in the repo.** This is the same rule as Week 1, now extended to the GitHub SSH key the agent creates. The agent will not write the private key anywhere outside `~/.ssh`.
- **`pg_dump` nightly backup is required — set it up now, it is not optional.** The `deploy-safely` skill includes the nightly backup wiring. Before any database change or deploy, a `pg_dump` is taken. This was learned the hard way; it is a hard rule.
- **Tests run against a local/throwaway database — never production.** The test suite runs in Docker on your laptop, pointing at a local container, never at the live server. Never point a test, seed, or script at the live database.
- **Secrets never get committed.** `.env`, keys, and passwords are git-ignored. The dashboard template ships with `.env.example` — copy it to `.env` on the machine that needs it, fill it in, and never push `.env`. If a secret appears in a file that will be committed, the agent stops and moves it.
- **Never edit live on the server.** The pipeline is the bouncer. Make changes on your laptop, test locally, push, let the pipeline ship it. The "I'll just fix this one thing on the server at 11pm" habit is what the pipeline exists to kill.
- **Don't merge a broken branch.** A branch is a side-copy where you try changes. Only merge after tests are green. Merging red code takes your own site down.

---

## Don't want to build it yourself?

We'll wire your CI/CD and the dashboard shell and hand you the keys. If you'd rather not spend the night learning Docker and SSH, our Pro Consulting team stands up your GitHub repo, the green-test auto-deploy pipeline, and the live dashboard shell at your domain — then walks you through the controls so you genuinely own it. One seat per industry per chapter.
