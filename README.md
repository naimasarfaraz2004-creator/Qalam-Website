# Qalam by Naima — Calligraphy, Keepsakes & Little Joys

A static, zero-build storefront for **Qalam by Naima**, featuring interactive category filtering, search, wishlist drawer, shopping bag with promo code (`QALAM10`), live Custom Studio keepsake customizer, FAQ accordion, and copy-ready order inquiry summaries.

## Project Structure

- `index.html` — Complete storefront (Tailwind CSS CDN, Lucide icons, Google Fonts, inline JS)
- `assets/` — Optimized studio photography (`hero.jpg`, `framed-print.jpg`, `bookmarks.jpg`, `hamper.jpg`, `workshop.jpg`)
- `vercel.json` — Static hosting configuration for Vercel

## Deploy to GitHub & Vercel

1. **Create a GitHub repository** at https://github.com/new (e.g. `qalam-by-naima`).
2. **Upload files or push via Git:**
   - Web UI: Click **Add file → Upload files**, upload `index.html`, `vercel.json`, `README.md`, and the `assets/` folder, then click **Commit changes**.
   - Or Git CLI from this unzipped folder:
     ```bash
     git init
     git add .
     git commit -m "Initial Qalam by Naima storefront"
     git branch -M main
     git remote add origin https://github.com/<your-username>/<repo-name>.git
     git push -u origin main
     ```
3. **Import into Vercel** at https://vercel.com/new:
   - Select your GitHub repository and click **Import**.
   - Leave **Framework Preset** as **Other** (no build command needed).
   - Click **Deploy**.
