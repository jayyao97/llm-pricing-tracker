# LLM Pricing Tracker

A static LLM API pricing tracker. The page reads from `data/prices.json`, displays date-versioned prices, and supports search, provider filtering, and selected model comparison.

See [Billing notes](docs/billing-notes.md) for how to count cache hits, reasoning tokens and partial responses when estimating a bill.

## Directory

```text
.
├── index.html
├── styles.css
├── src/
│   └── app.js
├── data/
│   ├── meta.json
│   ├── prices.json
│   └── snapshots/
│       └── YYYY/
│           └── MM/
│               └── YYYY-MM-DD.json
├── assets/
│   ├── favicon.svg
│   └── providers/
├── docs/
│   ├── assets.md
│   ├── billing-notes.md
│   └── data-schema.md
├── CHANGELOG.md
├── _headers
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Local Preview

Browsers usually block `file://` pages from fetching local JSON. Preview with any static server:

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

Do not open `index.html` directly from Finder or a `file://` URL. The page fetches `data/prices.json`, and browsers block that request for local files.

## Deployment

Recommended: Cloudflare Pages direct upload from GitHub Actions.

This project is a public static site. GitHub Actions builds the generated dataset and deploys the repository root to the Cloudflare Pages project `openllmprices` after every push to `master`, so Cloudflare does not need GitHub App access to the repository.

One-time Cloudflare setup:

1. Create a Cloudflare Pages project named `openllmprices`.
2. Add `openllmprices.com` as a custom domain in the Pages project.
3. Let Cloudflare create or update the DNS records.
4. Create a Cloudflare API token that can deploy Pages projects.
5. Add these GitHub repository secrets:
   - `CLOUDFLARE_API_TOKEN`
   - `CLOUDFLARE_ACCOUNT_ID`
6. Merge to `master` or run the `Deploy to Cloudflare Pages` workflow manually.

The `_headers` file keeps `/`, `index.html`, and `data/prices.json` revalidated. Versioned CSS and JavaScript use long browser cache lifetimes; provider icons use a shorter cache because their URLs are not versioned.

Before pushing a release, run:

```bash
node scripts/build-data.mjs
node scripts/validate-data.mjs
node --check src/app.js
node scripts/test-comparison-presets.mjs
```

When changing `styles.css` or `src/app.js`, bump the query version in `index.html` so browsers request the updated asset.

## Updating Prices

1. Add or update a snapshot in `data/snapshots/YYYY/MM/YYYY-MM-DD.json`.
2. Keep an official source URL for every model price.
   Review `comparisonGroup` for every added or updated model. Move the relevant preset to the latest model in that tier and set the superseded model to `null`. New snapshots require explicit membership (or `null`) for every model; validation rejects missing groups and duplicate providers within a group. See `docs/data-schema.md` for the four tiers.
3. Rebuild the generated dataset.
4. Run validation:

```bash
node scripts/build-data.mjs
node scripts/validate-data.mjs
```

The default unit is USD / 1M tokens. Use `modalities` for model input/output capabilities, `modalities.documents` for direct document inputs such as PDF, and `pricingItems` for each distinct billable rule, including context tiers, cache read/write pricing, cache storage duration, and modality-specific pricing.

The date selector only lists dates that have snapshots. If a URL requests a date that does not exist, the app falls back to the latest snapshot on or before that date, or the earliest snapshot if the requested date predates the dataset.
