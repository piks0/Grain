# Grain — wallpaper pack site

A single static page (`index.html`), no build step, no dependencies.

## Deploy on Vercel

**Fastest — Vercel CLI:**
```bash
npm i -g vercel
cd wallpaper-site
vercel
```
Follow the prompts (link/create a project) then `vercel --prod` to go live.

**Or via GitHub:**
1. Push this folder to a new GitHub repo.
2. Go to vercel.com → Add New Project → import the repo.
3. Framework preset: "Other" (it's static — no build command needed).
4. Deploy.

## What's in here
- `index.html` — the entire site (HTML/CSS/JS inline)
- `vercel.json` — enables clean URLs
- 6 wallpaper "packs" (Ember, Glacier, Nightfall, Terra, Neon Grid, Mono) are rendered as generated gradient/texture art in CSS — swap these for real exported wallpaper images whenever you have them (just replace the `.art-*` background rules or point `<div class="zoom">` at real `<img>` files).

## Customizing
- Copy, pricing, and pack metadata all live in the `PACKS` array near the bottom of `index.html`.
- Colors/fonts are CSS custom properties at the top of the `<style>` block (`:root`).
