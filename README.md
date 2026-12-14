# NetWorth Pro

A private, encrypted net worth tracker for personal finance. It's a static web app with no server and no account. Your data is encrypted in the browser with a key derived from your master password.

## Features

- Multiple profiles, each with its own assets, liabilities, cash flow, budgets and goals
- "All profiles" view: combined net worth, assets, liabilities, cash flow and goals across every profile (read-only), with a combined PDF report and a breakdown by profile
- Assets by type: stocks, mutual funds, FDs, EPF/PPF/NPS, gold, crypto, property and cash
- Live prices for stocks on about 40 exchanges worldwide (through the Cloudflare proxy), mutual fund NAVs (MFapi.in), and cryptocurrencies in ₹ (CoinGecko)
- Day change and 1-month trend lines for each holding
- SIP and SWP plans for mutual funds, with next due dates
- Liabilities with payoff timelines, budgets, goals and insights
- Light, dark and AMOLED themes; PDF report per profile
- Fingerprint or face unlock, auto-lock, encrypted backups
- Installable as an app, with offline access to the app itself

## Files

    index.html              the app (all code in one file)
    sw.js                   offline cache for the app
    manifest.webmanifest    install settings
    icon-192.png, icon-512.png, icon.svg   app icons
    proxy/worker.js         Cloudflare Worker for stock prices, search and history
    proxy/README.md         proxy deployment notes
    .nojekyll               tells GitHub Pages to serve files as they are

## 1. Deploy the proxy (Cloudflare)

1. In the Cloudflare dashboard, go to **Workers & Pages → Create → Create Worker**. Name it `networth-proxy` and deploy the placeholder.
2. Click **Edit code**, replace the code with `proxy/worker.js`, and click **Deploy**.
3. Go to **Settings → Variables and Secrets → Add**:
   - Name: `ALLOW_ORIGIN`
   - Value: `https://<your-github-username>.github.io`
   - Save, then deploy again.
4. Copy the Worker address, for example `https://networth-proxy.<your-subdomain>.workers.dev`.

## 2. Deploy the app (GitHub Pages)

1. Create a public repository, for example `networth-pro`.
2. Upload every file in this folder to the top level of the repository. Keep the hidden `.nojekyll` file.
3. Go to **Settings → Pages**. Set **Source** to **Deploy from a branch**, **Branch** to `main`, and the folder to `/ (root)`. Save.
4. Once the site is live, tick **Enforce HTTPS**.

Your app will be at `https://<your-username>.github.io/networth-pro/`.

## 3. Connect the app to the proxy

1. Open the app, create your vault with a master password of at least 10 characters, and keep it safe.
2. Go to **Settings → Live prices**.
3. Paste the Worker address into **Proxy URL**. Leave the other endpoint fields empty; the app uses the proxy automatically.
4. Click **Save endpoints**.

## Test

- `https://<worker>/quote/RELIANCE` should return JSON with a price.
- `https://<worker>/search?q=tata` should return a list of companies.
- In the app, open Assets → Add → Equity, type `tata`, and suggestions should appear.

## Install on your phone

- **Android Chrome:** menu → **Install app**
- **iPhone Safari:** Share → **Add to Home Screen**
- **Desktop Chrome or Edge:** the install icon in the address bar

## Notes

- Your financial data is never sent anywhere. Only stock symbols and fund codes go to the proxy and to MFapi.in.
- If you forget the master password, the data can't be recovered. Export encrypted backups regularly from Settings.
- Yahoo Finance and MFapi.in are third-party services that can change or limit requests. If prices fail, the app shows the reason on each holding.
