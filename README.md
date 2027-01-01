# Qalam by Naima — Calligraphy, Keepsakes & Little Joys

A mobile-friendly static storefront featuring scroll reveal animations, subtle ambient motion, a floating mobile bottom dock, interactive Custom Studio, wishlist & bag drawers (`QALAM10`), and **Vercel Web Analytics** enabled.

## What's Inside

- `index.html` — Complete storefront with **Vercel Web Analytics** (`/_vercel/insights/script.js`)
- `package.json` — Declares `@vercel/analytics` (if you later run `npm i @vercel/analytics`)
- `assets/` — Optimized studio photography (`hero.jpg`, `framed-print.jpg`, `bookmarks.jpg`, `hamper.jpg`, `workshop.jpg`)
- `vercel.json` — Clean static hosting config for Vercel

## Enable Vercel Web Analytics & Deploy

1. Upload this folder to a GitHub repository (or push via Git).
2. Import the repo in **Vercel** (`Framework Preset: Other`, no build command needed) and click **Deploy**.
3. Open your project in **Vercel Dashboard → Analytics → Enable**.
4. Because `index.html` already includes the official Vercel Web Analytics script and `trackEvent()` calls, page views and `add_to_bag` events start tracking automatically after your next deploy!
