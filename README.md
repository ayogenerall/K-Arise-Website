# K-Arise African Grocery — website

Static site, no build step. Deploy as-is on Vercel.

## Push to GitHub
```bash
cd "K-Arise Vercel Site"
git init
git add .
git commit -m "K-Arise African Grocery website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/karise-website.git
git push -u origin main
```
(Create the empty repo `karise-website` on github.com first — no README, no .gitignore.)

## Deploy on Vercel
1. Go to vercel.com → Add New → Project.
2. Import the `karise-website` GitHub repo (every future `git push` redeploys automatically).
3. Framework preset: **Other**. Build command: *none*. Output directory: `./` (root).
4. Click Deploy. Add your domain under Project → Settings → Domains.

## What's inside
- `index.html` — the whole storefront (shop, search, product pages, cart, checkout, recipes, account, staff admin at `/#/admin`).
- `images/products/` — real K-Arise product photos (`name.webp` 1000px, `name-sm.webp` 480px).
- `images/samples/` — stand-in photos from the design mockups for items not photographed yet.
- `vercel.json` — caching + security headers.

## Before launch
- Prices and stock are placeholders (except Dried Bitter Leaves, $2.99). Edit them in Staff admin or update `REAL_PRODUCTS` in `index.html`.
- Orders, accounts and admin edits are saved in each visitor's browser only. Connect a database (e.g. Supabase) and a payment provider (e.g. Stripe) before taking real orders.
- **Online ordering is switched off** (`ONLINE_ORDERING = false` in `index.html`). The cart works as a shopping list and checkout shows a "call or visit us" page. Only turn it on once orders reach the store and payments are real.
- Staff admin passcode `karise-admin` is a preview gate, not real security.
- Add the store street address and hours in Staff admin → Store settings (store email is set to karisestoresllc@gmail.com).
