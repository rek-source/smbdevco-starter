---
name: run-local-model
description: Use when an owner wants to run an open-weight AI model on their own server so no business query ever leaves their building. Referenced in Week 9 as the maximum-privacy option alongside the owner's Claude API key.
---

## When to use this skill

Use this skill when the owner says something like "I don't want my business questions going to a cloud server" or "I want to run the AI myself." It is also the right path when ongoing per-token API costs become a concern for high-volume routine questions.

This is an option, not a requirement. Many owners run a **hybrid**: the local model handles routine, private, high-frequency queries (daily briefings, invoice lookups, simple Q&A), and the Claude API handles hard reasoning tasks, drafting, and anything that needs top-tier quality. That is a completely reasonable setup and often the best one.

**Never push an owner toward this path if they are happy with their API key.** The hosted Claude API is easier to maintain, more capable, and costs nothing until they're doing meaningful volume. This skill exists for owners who explicitly want it.

---

## Honest trade-offs

Tell the owner this before you start:

> "Running a local model means your questions never leave your building — which is real privacy. The trade-off is that a small server can only run smaller models, and smaller models are less capable and slower than the hosted Claude API you already have. For simple lookups and routine questions, a local model handles it fine. For complex reasoning, drafting proposals, or anything where quality really matters, you'll want to keep using your Claude key. Most owners run both — local for the everyday stuff, API for the hard stuff. Does that make sense for what you want?"

Wait for a genuine yes before proceeding. This is a heavier setup than most weeks — it only makes sense if the owner understands what they're getting.

---

## Before you start

Check that their server can handle it.

### Memory check

Run on the server:

```bash
free -h
```

Minimum viable sizes:
- 8 GB RAM → can run a 7B-parameter model (capable for Q&A, limited reasoning)
- 16 GB RAM → can run a 13B model comfortably
- 32 GB+ RAM → can run a 30B+ model; noticeably better quality

If they have less than 8 GB, be direct:

> "Your server has [X] GB of RAM. That's not enough to run even the smallest useful model without it being painfully slow. You have two options: upgrade the server, or keep using the Claude API — which for most owners is the right call anyway."

Do not proceed on an underpowered box. A slow model that takes 45 seconds per response will be abandoned.

### GPU check (optional but good)

```bash
nvidia-smi 2>/dev/null || echo "No NVIDIA GPU detected"
```

GPU is not required — modern local model runners work on CPU — but a GPU makes a meaningful speed difference. Note what the server has and set expectations accordingly.

---

## Steps

### Step 1 — Install a local model runner

The standard choice is **Ollama**. It is the simplest option with the widest model support and sensible defaults.

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Confirm it installed:

```bash
ollama --version
```

Ollama binds to `localhost:11434` by default. **Leave it there.** It should not be publicly exposed. If the server has a firewall, confirm port 11434 is not open to the internet:

```bash
sudo ufw status | grep 11434
# Should be absent from the list or explicitly blocked
```

### Step 2 — Pull a model

Start with a small, proven model. `llama3.2:3b` is a reasonable floor for Q&A. `llama3.1:8b` is a better default if the RAM supports it.

```bash
# 3B model — works on 8 GB RAM
ollama pull llama3.2:3b

# 8B model — works on 16 GB RAM, noticeably better
ollama pull llama3.1:8b
```

Wait for the download to complete. Show the owner the model size so they know what landed on their server:

```bash
ollama list
```

Only pull models from the official Ollama library at `ollama.com/library`. Do not pull model weights from random URLs, GitHub links, or third-party sources. Supply-chain risk on model weights is real — untrusted weights can contain embedded instructions that manipulate the model's behavior.

### Step 3 — Test it manually

Run a quick question directly:

```bash
ollama run llama3.1:8b "What is accounts receivable in one sentence?"
```

Show the owner the response. If it's coherent and reasonably fast, proceed. If it takes more than 30 seconds on a simple question, the box is underpowered for this model — consider dropping to the 3B or reconsidering the path.

### Step 4 — Wire the business brain to use the local model as an option

In the business brain's config (`.env`), add the local model endpoint alongside the existing Claude API key:

```
# .env — add these lines
LOCAL_MODEL_ENABLED=true
LOCAL_MODEL_ENDPOINT=http://localhost:11434/v1
LOCAL_MODEL_NAME=llama3.1:8b
```

In the business brain's routing logic, add a mode selector — the owner can specify which model to use per query type, or set a default:

```js
// Example routing logic (adapt to whatever the brain uses)
const model = options.useLocal
  ? { baseURL: process.env.LOCAL_MODEL_ENDPOINT, model: process.env.LOCAL_MODEL_NAME }
  : { apiKey: process.env.ANTHROPIC_API_KEY, model: 'claude-3-5-haiku-20241022' };
```

The intent is: the owner does not have to choose manually every time. Routine lookups route to local by default; hard reasoning tasks route to the API. They can override either direction.

### Step 5 — Test a real business question

Run an actual question from the business brain against the local model:

```
"What invoices are overdue right now? List them with the customer name and amount."
```

Confirm the answer comes back, traces to real data in their Postgres, and is correct. That is the proof.

---

## The rails

- **Never expose the model endpoint to the public internet.** Ollama on `localhost:11434` is correct. If the owner asks about accessing it from their phone or another computer, go through the existing authenticated reverse proxy — never open the port directly.
- **Only pull weights from the official Ollama library.** Random model files from GitHub, Discord, or third-party sites are not safe.
- **It is an option, not a replacement.** Keep the Claude API key in `.env` and working. A local model outage should not break the whole brain.
- **Never force this on an owner who is happy with the API.** This skill is for privacy-first owners and cost-sensitive high-volume cases only.

---

## Ongoing maintenance

The local model does not update itself. When the owner wants a newer or better model later:

```bash
ollama pull llama3.2:latest   # or whatever the new version is
ollama rm llama3.1:8b         # optional: remove the old one to free disk
```

Disk space note: each model is 4–8 GB on disk. Make sure the server has headroom before pulling a larger one.

---

## The win

When the test question returns a correct answer from the local model, say:

> "That answer came from a model running on your server. It looked up your business data, reasoned over it, and answered — and none of it left your building. Your Claude API key is still there for anything that needs heavier lifting. You now have both options."
