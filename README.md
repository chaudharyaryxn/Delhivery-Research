# Delhivery — From Logistics Company to India's Data Infrastructure

Evidence-first interactive research site. No fake numbers. Every claim sourced.

## Deploy to Vercel in 3 steps

### Option A — Vercel CLI (fastest)

```bash
# 1. Install Vercel CLI
npm i -g vercel

# 2. Navigate to this folder
cd delhivery-research

# 3. Deploy
vercel
```

Follow the prompts (link to existing project or create new). Your site will be live at a `.vercel.app` URL in ~30 seconds.

To deploy to production:

```bash
vercel --prod
```

---

### Option B — GitHub + Vercel Dashboard (no CLI needed)

1. Create a new GitHub repo and push this folder:
   ```bash
   git init
   git add .
   git commit -m "init: delhivery research site"
   git remote add origin https://github.com/YOUR_USERNAME/delhivery-research.git
   git push -u origin main
   ```

2. Go to [vercel.com](https://vercel.com) → **Add New Project**

3. Import your GitHub repo

4. Framework Preset: **Other** (it's a static site)

5. Click **Deploy** — done.

Every subsequent `git push` auto-deploys.

---

### Option C — Drag and drop (zero setup)

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag the entire `delhivery-research` folder onto the page
3. Deploy

---

## Custom domain

In Vercel dashboard → Project → Settings → Domains → add your domain.

---

## What's in this project

```
delhivery-research/
├── index.html      # Complete single-file research site
├── vercel.json     # Vercel routing + security headers
└── README.md       # This file
```

No build step. No npm install. No framework. Pure HTML/CSS/JS.

---

## Research date

June / July 2026. All figures from cited primary sources.
Not investment advice. Not affiliated with Delhivery.
