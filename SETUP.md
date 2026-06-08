# SETUP — Start here (the only part you do by hand)

Welcome. This is the one and only set of instructions you follow yourself. It takes about 20–30 minutes. After this, your AI assistant does the work and you just approve it.

There are four installs and one "go." Do them in order. If anything looks different on your screen than what's written here, that's normal — just follow the website's own prompts, or ask your assistant once it's running.

> **You'll need:** a computer (Mac, Windows, or Linux), about 30 minutes, and a credit card later (for a ~$12/year domain and a ~$6/month server — that's the whole cost of owning your stack).

---

## 1. Install Node.js (the engine the tools run on)

1. Go to **https://nodejs.org**
2. Click the big button that says **"LTS"** (it's the recommended, stable version).
3. Open the downloaded file and click through the installer (Next → Next → Install). Accept the defaults.

You don't need to understand what it does. It's the engine. ✅

## 2. Install your AI assistant (Claude Code)

1. Open your **Terminal**:
   - **Mac:** press `Cmd+Space`, type `Terminal`, press Enter.
   - **Windows:** press the Start key, type `PowerShell`, press Enter.
   - **Linux:** open your Terminal app.
2. In that black window, type this exactly and press Enter:
   ```
   npm install -g @anthropic-ai/claude-code
   ```
3. When it finishes, type `claude` and press Enter. Follow the prompts to log in.

> Prefer Codex instead of Claude? You can use it — this project works with both. Install it per its own instructions and open this folder; the file `AGENTS.md` gives it the same orders. The rest of this guide assumes Claude Code.

## 3. Install Zed (your editor — where you'll see your project)

1. Go to **https://zed.dev**
2. Download it for your computer and install it (drag to Applications on Mac, or run the installer).
3. Open Zed once so it's ready. That's it for now.

## 4. Add the Superpowers skills (gives your assistant proven methods)

1. In your Terminal, with `claude` running, type these two lines (press Enter after each):
   ```
   /plugin marketplace add obra/superpowers-marketplace
   /plugin install superpowers@superpowers-marketplace
   ```
2. Follow any prompts to confirm, then restart `claude` if it asks you to.
3. These are battle-tested engineering skills your assistant will lean on. You don't use them directly — it does.

## 5. Open your SMBDEVCO project and say go

1. In Zed: **File → Open Folder** → choose this `smbdevco-starter` folder.
2. Open the Terminal inside Zed (or your normal Terminal pointed at this folder) and run:
   ```
   claude
   ```
3. Type this and press Enter:
   > **"Read CLAUDE.md and begin my onboarding."**

That's it. From here on, your assistant reads its instructions, introduces itself, and walks you through buying your domain, standing up your server, and building your first system — one step at a time, with you approving each move.

---

### A couple of promises to yourself
- **You own everything.** The domain is in your name, the server is your account, the code and data are yours, the AI key is yours. Nobody can switch it off or raise your price.
- **You don't have to know how it works.** You have to make decisions and click "yes." Your assistant handles the rest.

Welcome to owning your stack. 🛠️
