# Trade Size Calculator – Simple (Unlisted)

Simple Edition with **1% risk** default, **Leverage 1×**, and Binance **fee 0.06%** (per side) and **slippage 0.02%** defaults.
Includes an **optional toggle** for Balanced Adds (OFF by default).

## Files
- `index.html` — the web app
- `robots.txt` — `Disallow: /` to discourage indexing (unlisted feel)
- `vercel.json` — routing config for Vercel

## Deploy on Vercel (recommended)
1. Create a private GitHub repo (e.g., `tsc-simple-unlisted`) and upload `index.html`, `robots.txt`, `vercel.json`.
2. Go to https://vercel.com → **New Project** → Import your repo.
3. Framework: **Other** → leave build command empty → Output Directory: `/`.
4. Deploy → you get a URL like `https://tsc-simple-yourname.vercel.app`.

Keep it **unlisted** by not sharing the URL publicly (robots.txt discourages indexing but is not a password).

## Alternative: Netlify Drop
- https://app.netlify.com/drop → drag & drop `index.html` → instant URL (optional add robots later).

## Offline
Open `index.html` in any browser. The "Download .html (offline)" button saves a self-contained copy.
