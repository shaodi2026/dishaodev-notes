# Di Shao Dev Notes — GitHub Pages Affiliate Content Site

A plain HTML/CSS static site (no build step) hosting genuine-review articles about Di Shao's real project and freelance work. Prepared December 8, 2026. **Not yet published** — publishing requires creating a GitHub repo and enabling Pages (steps below).

## Files

```
affiliate-site/
├── index.html                  Homepage — article list
├── about.html                  About Di Shao
├── disclosure.html             Affiliate / advertising disclosure (FTC-style)
├── style.css                   Shared stylesheet
├── articles/
│   ├── crypto-grid-dca-backtester.html      SolGrid backtest results (real data, Dec 7, 2026)
│   ├── cleaning-messy-csv-python.html       CSV-cleaning workflow / toolkit
│   └── selling-python-automation-fiverr.html  Fiverr new-seller setup notes (Dec 7, 2026)
└── README.md                   This file
```

## Content rules baked in

- Every article carries an "Ad / affiliate disclosure" note at the top and links to `disclosure.html`.
- Fiverr Affiliates was declined on December 9, 2026 (channel closed, no appeal). Fiverr placeholders were replaced on December 10, 2026 with direct links to the seller's own Gigs (labeled as direct links, not affiliate links). Remaining placeholders: `[AFFILIATE LINK: CoinGecko]`, `[AFFILIATE LINK: Contra]` — no affiliate IDs are invented.
- All numbers come from real work: SolGrid live backtest of December 7, 2026 (SOL grid ±40% −6.75% vs buy-and-hold −40.41%; JUP +0.58% vs −24.47%; BONK −2.31% vs −36.13%; 0.25%/side fees); CSV toolkit self-test (10→9 rows, 1 dup / 1 bad email / 1 bad phone / 1 outlier); Fiverr Gigs published December 7, 2026 at $40/$90/$180, $50/$120/$250, $30/$70/$150, zero completed orders at time of writing.
- No income promises, no fake reviews/testimonials. Earnings-related statements are dated and framed as personal experience.

## Publish steps (GitHub Pages)

Suggested repo name: **`dishaodev-notes`** (public). Resulting URL: `https://shaodi2026.github.io/dishaodev-notes/`.

1. Create the repo: go to https://github.com/new, owner `shaodi2026`, name `dishaodev-notes`, **Public**, do **not** initialize with a README (this folder already has one). Click **Create repository**.
2. Make sure the repo is selected in the Muse GitHub App installation (Settings → Integrations/Applications → the app → Repository access → include `dishaodev-notes`), otherwise automated pushes will 403.
3. Push the contents of this folder to the repo root on branch `main` (files must sit at the repo root, not inside an `affiliate-site/` subfolder, so `index.html` is served at the site root).
4. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, folder: `/ (root)` → Save.**
5. Wait 1–2 minutes, then open `https://shaodi2026.github.io/dishaodev-notes/` and check: homepage loads, all three article links work, `style.css` applied, disclosure page reachable.
6. Optional custom domain later: Settings → Pages → Custom domain (requires buying a domain — a paid step, ask first).

## After publishing

- Fiverr slots now link directly to the seller's own Gigs; keep the "direct link, not an affiliate link" labeling next to them.
- Update the Fiverr article with real order data once orders exist (edit the "zero completed orders" lines and the date stamp — do not silently rewrite history; add an "Updated:" line).
- New articles: copy an existing article file, keep the disclosure note at top, link it from `index.html`.
