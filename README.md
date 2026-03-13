# openclaw-moltworker-cloudflare-edgar 🏦

> A no-code/low-code AI agent that monitors SEC EDGAR filings and delivers summaries to your phone via Telegram — built on OpenClaw + Cloudflare Moltworker and powered by Anthropic Claude.

---

## What Is This?

EDGAR_FETCHER is a personal AI agent that watches the SEC's public filing database (EDGAR) for new filings from any stock you care about, summarizes them using Claude AI, and sends you alerts on Telegram.

You don't write any monitoring code. You don't set up any cron jobs. You just **talk to the bot** — tell it which tickers to watch, and it figures out the rest.

**Example conversation:**
```
You:  Watch NVDA and alert me on any new filings
Bot:  EDGAR feed is live. I can see recent NVDA filings.
      Let me record what's already filed so I only alert
      you on new ones, then set up monitoring.
      Done. Checking every 30 minutes. I'll ping you when
      new filings drop — 10-Ks, 8-Ks, Form 4s, everything.
```

That's it. No code. No config files. Just a conversation.

---

## How It Works

This project is built on top of **[Cloudflare Moltworker](https://github.com/cloudflare/moltworker)**, which runs **[OpenClaw](https://github.com/openclaw/openclaw)** (an open-source AI agent) inside a Cloudflare Sandbox container.

### Architecture

```
You (Telegram on your phone)
        ↕
  Telegram Bot API
        ↕
Cloudflare Worker
[moltbot-sandbox.yourname.workers.dev]
        ↕  [protected by Cloudflare Zero Trust / Access]
Cloudflare Sandbox Container
[OpenClaw AI Agent]
        ↕               ↕               ↕
  Anthropic Claude   Cloudflare R2   SEC EDGAR RSS
  (summarization)  (persistent       (free public
                    memory)           filing data)
```

### What each piece does

| Component | Role |
|-----------|------|
| **Cloudflare Worker** | Routes requests, handles auth, proxies traffic to the container |
| **Cloudflare Sandbox** | Runs the OpenClaw AI agent in an isolated micro-VM on Cloudflare's edge |
| **Cloudflare Zero Trust / Access** | Protects your admin panel — only you can access it |
| **Cloudflare R2** | Stores the agent's memory (paired devices, conversation history, last-seen filings) across container restarts |
| **OpenClaw** | The AI agent runtime — connects to Telegram, manages conversations, runs tasks |
| **Anthropic Claude** | The AI brain — reads SEC filings and writes human-readable summaries |
| **SEC EDGAR RSS** | Free public RSS feeds from the SEC for every company's filings |
| **Telegram** | Your alert delivery channel — where you talk to the bot and receive notifications |

---

## Prerequisites

Before you start, you'll need accounts at:

| Service | What For | Cost |
|---------|----------|------|
| [Cloudflare](https://dash.cloudflare.com) | Hosts everything | Workers Paid plan: $5/mo |
| [Anthropic](https://console.anthropic.com) | Claude API for AI | Pay-as-you-go (start with $5) |
| Telegram | Chat interface & alerts | Free |
| [Docker Desktop](https://docker.com) | Builds container images | Free |
| [Node.js v18+](https://nodejs.org) | Runs Wrangler CLI | Free |

**Estimated monthly cost:** ~$34.50/mo if the container runs 24/7. Set `SANDBOX_SLEEP_AFTER=10m` to sleep when idle and reduce this to ~$10-11/mo.

---

## Step 1 — Create Your Cloudflare Account

1. Sign up at [dash.cloudflare.com](https://dash.cloudflare.com)
2. Note your **Account ID** — it's in the URL after logging in:
   `https://dash.cloudflare.com/YOUR_ACCOUNT_ID/...`
3. Note your **Workers subdomain** — go to **Compute → Workers**, it looks like `yourname.workers.dev`

---

## Step 2 — Activate the Workers Paid Plan

Cloudflare Sandbox containers require the paid plan.

1. Go to **Compute → Workers → Plans**
2. Upgrade to **Workers Paid** ($5/month)

---

## Step 3 — Create Your Telegram Bot

1. Open Telegram, search for **@BotFather**
2. Send `/newbot`
3. Choose a display name (e.g. `EDGAR Fetcher`)
4. Choose a username ending in `bot` (e.g. `edgarfetcher_yourbot`)
5. **Copy the bot token** BotFather gives you — treat it like a password

To get your **Telegram user ID**:
1. Search for **@userinfobot** in Telegram
2. Send it any message — it replies with your user ID

Save both values somewhere safe.

---

## Step 4 — Get an Anthropic API Key

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Create an account and add a payment method
3. Add at least $5 in API credits
4. Go to **API Keys → Create new key**
5. **Copy it immediately** — it's only shown once

---

## Step 5 — Install Tools on Your Mac

### Node.js
Download the **Apple Silicon (ARM64)** version from [nodejs.org](https://nodejs.org) and install it.

Verify:
```bash
node --version
```

### Wrangler CLI
```bash
sudo npm install -g wrangler
```

If you get an EACCES error:
```bash
sudo chown -R $(id -u):$(id -g) ~/.npm
npm install -g wrangler
```

### Log in to Cloudflare
```bash
wrangler login
```
> **Tip for Mac users:** If Safari blocks the localhost OAuth callback, temporarily set Chrome as your default browser, run the command, then switch back.

### Docker Desktop
Download **Docker Desktop for Apple Silicon** from [docker.com](https://docker.com). Install it and make sure it's running — you'll see the whale icon in your menu bar.

---

## Step 6 — Clone and Set Up Moltworker

```bash
git clone https://github.com/cloudflare/moltworker
cd moltworker
npm install
npm audit fix
```

### Upload Your Secrets to Cloudflare

Run each command below and paste your value when prompted. **These are never stored in your local files** — Wrangler uploads them directly to Cloudflare's secret store.

```bash
# Your Anthropic API key
npx wrangler secret put ANTHROPIC_API_KEY

# A strong password of your choice — used to access the Control UI
npx wrangler secret put MOLTBOT_GATEWAY_TOKEN

# Your Zero Trust team domain (set this up in Step 8 below)
# e.g. yourname.cloudflareaccess.com
npx wrangler secret put CF_ACCESS_TEAM_DOMAIN

# The AUD tag from your Access application (set this up in Step 8 below)
npx wrangler secret put CF_ACCESS_AUD

# Your Telegram bot token from BotFather
npx wrangler secret put TELEGRAM_BOT_TOKEN

# Who can message your bot:
# "pairing" = you must approve each user (recommended)
# "open" = anyone can chat (ok for personal use during testing)
npx wrangler secret put TELEGRAM_DM_POLICY
```

### Enable R2 Object Storage

In the Cloudflare dashboard, go to **Storage & Databases → R2**. Make sure it's active (free tier is fine).

### Deploy

```bash
npx wrangler deploy
```

Your worker is now live at: `https://moltbot-sandbox.yourname.workers.dev`

---

## Step 7 — Set Up R2 Persistent Storage

Without this, the bot loses all its memory (paired devices, conversation history, watchlist) every time the container restarts.

### Create an R2 API Token

1. Go to **Storage & Databases → R2 → Manage R2 API Tokens**
2. Click **Create Account API Token**
3. Name it something like `moltworker-r2`
4. Set permission to **Object Read & Write**
5. Apply to **All buckets**
6. Click **Create** — **copy both the Access Key ID and Secret Access Key immediately**

### Create the R2 Bucket and Upload Secrets

```bash
# Create the bucket
npx wrangler r2 bucket create moltbot-memory --cwd ~/moltworker

# Upload the R2 credentials
npx wrangler secret put R2_ACCESS_KEY_ID --cwd ~/moltworker
npx wrangler secret put R2_SECRET_ACCESS_KEY --cwd ~/moltworker
npx wrangler secret put CF_ACCOUNT_ID --cwd ~/moltworker
# Enter your Cloudflare Account ID when prompted
```

### Redeploy

```bash
npx wrangler deploy --cwd ~/moltworker
```

---

## Step 8 — Set Up Cloudflare Zero Trust (Access)

This protects your admin panel so only you can log in.

### Create a Zero Trust Team

1. In the Cloudflare dashboard, click **Zero Trust** in the left sidebar
2. Choose a team name — this becomes `yourteam.cloudflareaccess.com`
3. Select the **Free** plan

### Create an Access Application

1. Go to **Access controls → Applications → Add an application**
2. Choose **Self-hosted**
3. Set the domain to `moltbot-sandbox.yourname.workers.dev`
4. Under **Policies**, create a policy:
   - Name: `owner-only`
   - Action: **Allow**
   - Rule: **Emails** → enter your email address
5. Under **Login methods**, check **One-time PIN**
6. Save the application
7. Copy the **Application Audience (AUD)** tag from the Basic Information tab

### Upload the Access Secrets

```bash
npx wrangler secret put CF_ACCESS_TEAM_DOMAIN --cwd ~/moltworker
# Enter: yourteam.cloudflareaccess.com

npx wrangler secret put CF_ACCESS_AUD --cwd ~/moltworker
# Enter: the AUD tag you just copied
```

### Redeploy

```bash
npx wrangler deploy --cwd ~/moltworker
```

### Access Your Admin Panel

Go to: `https://moltbot-sandbox.yourname.workers.dev/_admin/`

You'll be prompted to log in via Cloudflare Access — enter your email and use the one-time PIN sent to your inbox.

---

## Step 9 — Connect Telegram

1. Open Telegram on your phone
2. Search for your bot by its username (e.g. `@edgarfetcher_yourbot`)
3. Tap **Start**
4. The bot will respond — if you see a pairing code, go to the admin panel and approve the pairing request under **Pending Pairing Requests**
5. Once approved, you're connected

---

## Step 10 — Start Monitoring SEC Filings

Now just talk to your bot in Telegram. Here's how to get started:

**Set its identity:**
```
You are an SEC filing watcher. Monitor EDGAR RSS feeds 
for new filings from my watchlist and send me summaries 
via Telegram.
```

**Give it your watchlist and timezone:**
```
Watch NVDA, AAPL, MSFT. I'm in US Eastern Time.
```

The bot will:
1. Connect to EDGAR live
2. Record all currently-filed documents (so it only alerts you on *new* ones)
3. Set up 30-minute polling
4. Send you a Telegram message whenever a new filing appears

---

## Security Notes

- **Never commit secrets to GitHub.** All secrets are stored in Cloudflare's secret store via Wrangler — they are not in your local files.
- **Use `pairing` mode** for `TELEGRAM_DM_POLICY` when sharing your bot publicly — this requires you to approve each new user.
- **Cloudflare Access** protects your admin panel — the `/_admin/` route is locked behind Zero Trust authentication.
- **Your bot token** controls your Telegram bot entirely — keep it private.

---

## Useful Commands

```bash
# Deploy latest changes
npx wrangler deploy --cwd ~/moltworker

# View all uploaded secrets
npx wrangler secret list --cwd ~/moltworker

# View live logs
npx wrangler tail --cwd ~/moltworker

# Update a secret
npx wrangler secret put SECRET_NAME --cwd ~/moltworker
```

---

## Built With

- [Cloudflare Moltworker](https://github.com/cloudflare/moltworker) — the middleware layer
- [OpenClaw](https://github.com/openclaw/openclaw) — the AI agent runtime
- [Cloudflare Sandbox](https://developers.cloudflare.com/sandbox/) — container runtime
- [Cloudflare R2](https://developers.cloudflare.com/r2/) — object storage
- [Cloudflare Zero Trust](https://developers.cloudflare.com/cloudflare-one/) — authentication
- [Anthropic Claude](https://anthropic.com) — AI summarization
- [SEC EDGAR](https://www.sec.gov/cgi-bin/browse-edgar) — free public filing data

---

## Credits

This guide was built by working through Cloudflare's official Moltworker repository and OpenClaw documentation. All the hard infrastructure work is done by Cloudflare and the OpenClaw team — this repo documents the setup process end-to-end for anyone who wants to replicate it.
