# Transloka OS

A life + work + relationship manager for Nikhil & Pragati. Single HTML file, no build, no server.

## Deploy to Vercel (3 minutes)

**Easiest path — drag & drop:**

1. Go to https://vercel.com → sign up with GitHub or email (free tier is plenty)
2. Click **"Add New..." → "Project"** → at the bottom, click **"Browse"** under "deploy a folder"
3. Drag the entire `transloka-os` folder in
4. Hit **Deploy**
5. Done. You'll get a URL like `transloka-os-xyz.vercel.app` — bookmark it on both phones

**To use a custom domain (e.g. `us.kritrna.com`):**
Vercel dashboard → your project → Settings → Domains → add domain → follow DNS instructions

## How it works

- **Data lives in your browser's localStorage**, separately on each device. This means:
  - Your phone has its own copy, Pragati's phone has its own copy, your laptop has its own.
  - It's instant. No login. Just opens.
  - **Important:** to keep two devices in sync, use the Export JSON / Import JSON buttons in the footer, OR use the same browser profile across devices (Chrome sync).

- **To back up to Google Sheets:** click "export csv" in the footer. It downloads a CSV with all your data split into sections. Open Google Sheets → File → Import → paste it in.

- **To sync between you two without effort:** v2 will add a Supabase backend (20 min upgrade). For now: one person owns the "master" device, exports JSON weekly, the other imports.

## What's in the app

- **Today** — focus items for Nikhil, Pragati, and "Us" separately. Big checkboxes. The week's "one thing" anchor.
- **KritRNA** — 7 phases seeded with your real next steps (banking, DPIIT, IP, POC, incubators, seed prep, brand, foundation). Editable. Investor DD question vault.
- **Pragati's Learning** — three parallel 10-week tracks (Code → Instagram bot, Biology → KritRNA-fluent, Strategy & Voice → narrative leadership). Each week is a deliverable, not a topic.
- **Us** — "haven't done in a while" nudges, relationship timeline to marriage, date night ideas (Delhi-loaded), recent log.
- **Home** — chores with rotating ownership, repairs backlog (house painting is in there), grocery & garden.
- **Trips** — three tiers (Delhi → India → foreign), each with savings progress bar.
- **Week** — calendar spine. Everything else flows here.

## ADHD-proofing built in

- Max 3 focus items per person per day (you can add more, but the UI nudges restraint)
- No streaks, no guilt for skipping
- "Did it" buttons feel good (gradient fill animation)
- One thing per week as anchor when everything feels scattered
- Color separation by life area so brain doesn't have to sort

## Editing the seed data

Open `index.html`, search for `const SEED = {`. Everything there is what loads on first run. Edit, save, hard-refresh.

If you've already used the app and want to reset to new seed: footer → "reset".
