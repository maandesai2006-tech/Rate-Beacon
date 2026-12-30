# Rate Beacon

**Competitor rate tracking and demand signals for independent and franchise hotels, built on free data.**

**Live app:** https://rate-beacon.vercel.app (a demo page is at `/demo`)

Big hotel groups pay for tools like Lighthouse or OTA Insight to see what nearby hotels charge each night. Small owners and general managers usually check by hand. I've worked at IHG and Marriott-brand hotels, and Rate Beacon is the tool I wanted there: paste your hotel's TripAdvisor link, and it finds your competitors, tracks their prices every day, and shows where your rate sits against the market.

## What it does

- **Competitor rate grid.** Nightly rates for your hotel and 5 to 15 nearby competitors, up to 120 days out, colored by whether each rate is above or below that night's market median.
- **Automatic competitor discovery.** Lists every hotel in the area, geocodes them, and picks the nearest ones, so no list has to be built by hand.
- **Demand signal and advice.** A 0 to 100 score from competitor sell-outs and price momentum, with Raise, Low? and High hints per night.
- **Demand forecast with backtesting.** Stored forecasts are checked against what prices actually did, and the app reports honestly when a forecast is no better than a simple baseline.
- **Manager's report reader.** Reads the daily PDF reports that hotel systems email out and turns them into structured data.
- **Multi-account and secure.** Each hotel group's data is separated by Postgres row-level security; stored mailbox passwords are encrypted.

## Built with

Next.js 15 (App Router, TypeScript), Tailwind CSS 4, Supabase (Postgres with row-level security), Vercel Cron for daily price snapshots, the free Xotelo rate API, OpenStreetMap geocoding, and Google Gemini for reading unusual report layouts.

## What I learned

- Turning hotel revenue-management ideas (comp sets, rate parity, demand) into a working product.
- Designing a database so tenants cannot see each other's data even if an API route has a bug.
- Testing a forecast honestly with walk-forward backtests instead of trusting it.

## Try the data source first (10 seconds)

From any machine with Node 18+:

```bash
node scripts/test-xotelo.mjs "https://www.tripadvisor.com/Hotel_Review-g…-d…-Reviews-….html"
```

Paste your own hotel's TripAdvisor URL — it prints the live OTA offers for a
night two weeks out.

## Setup (~15 minutes, all free)

### 1. Supabase database (~5 min)

1. Create a free project at [supabase.com](https://supabase.com).
2. In the project's **SQL Editor**, paste and run each file in
   [`supabase/migrations/`](supabase/migrations/) in numeric order, `001` first.
   The last one (`008_tenant_isolation.sql`) is what stops one customer's
   account from reading another's.
3. From *Project Settings → API* copy three values: the **Project URL**, the
   **service_role key** (server-only — never expose it in a browser), and the
   **anon key**. The anon key is what lets the app connect as the signed-in
   account, so the database enforces the separation instead of the application
   code remembering to. Reveal each value before copying — the masked display
   is bullet characters, not the key.

### 2. Deploy to Vercel (~10 min)

1. Import the repo on [vercel.com](https://vercel.com). If it lives in a
   subfolder of a larger repo, set **Root Directory** to `rate-beacon`.
2. Add the environment variables from [`.env.example`](.env.example):
   `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_ANON_KEY`,
   `APP_SECRET` (any long random string — it encrypts stored credentials and
   derives each account's database identity), and `CRON_SECRET` (another long
   random string — protects the daily job).
3. Deploy. `vercel.json` registers a **daily cron at 06:00 UTC** that snapshots
   all rates; Vercel authenticates it automatically with `CRON_SECRET`.
4. Open **/api/system-check** and confirm *Tenant isolation* reads
   "Enforced by the database". Without the anon key the app still runs, but on
   the service key with row-level security bypassed — acceptable for a single
   owner, not for a second customer.

Open the site → **Create a profile** (paste the hotel's TripAdvisor link,
add competitors) → hit **Refresh rates** once. From then on the daily job
keeps the history building automatically. Profiles are per-baseline-hotel:
each one bundles a hotel, its market, notes, and its own competitor set,
switchable from the dashboard header.

### Local development

```bash
cp .env.example .env.local   # fill in your Supabase values
npm install
npm run dev                  # http://localhost:3000
```

## Competitor discovery (no hand-curated lists)

Every competitor set is derived from public data by the same pipeline, so it
works for any hotel anywhere — nothing is hand-authored:

1. **List** every hotel TripAdvisor knows in the hotel's location (Xotelo `/list`).
2. **Geocode** the ones not yet placed (OpenStreetMap Nominatim, ~1 req/s).
3. **Rank** by great-circle distance from the hotel and keep the nearest N as
   competitors; a few hotels around each competitor become map-only context.
4. **Store** the edges with their distance, so the dashboard can show why a
   hotel is in the set.

Run it from the dashboard (**Find competitors**), from the API
(`POST /api/discover?profileId=1[&baselineId=g..-d..]`), or standalone:

```bash
SUPABASE_URL=... SUPABASE_SERVICE_ROLE_KEY=... \
  node scripts/discover.mjs 1            # all baselines in profile 1
  node scripts/discover.mjs 1 g34550-d10637341 15 3   # one hotel, 15 comps, 3 extras each
```

Adding a new hotel and running discovery gives that hotel *its own* nearest
competitors rather than inheriting another hotel's set. Map-context hotels are
priced over a short 7-night window so the extra coverage stays cheap.

## Notes & limits

- **Request volume**: one Xotelo lookup per hotel per night — a daily snapshot
  of 6 hotels × 45 days ≈ 270 requests, spread over a couple of minutes with 4
  concurrent workers and retry/backoff. Keep the horizon modest; be polite to
  a free service (there's a [donate page](https://xotelo.com/donate.html)).
- **Hotel coverage**: any property with a TripAdvisor page that shows prices.
  If your own hotel isn't listed, leave "mine" unticked and type your rates
  straight into the *you* column — comparisons work the same.
- **Prices prefer the brand site's rate** (IHG.com, Marriott.com, …) when
  TripAdvisor's compare list carries it, falling back to the cheapest seller;
  the cheapest quote and the full seller list are stored too (hover a cell).
  A superscript "D" marks brand-direct rates.
- **Demand & advice are heuristics** built only from observable signals (comp
  sold-outs, median momentum). They're a starting point for a pricing
  decision, not a revenue-management system.
- The snapshot route runs up to 300 s per invocation; for very large
  horizon × hotel combinations call `POST /api/refresh?maxDates=30` in chunks.
- Xotelo is an unofficial free service — if it ever disappears, the data layer
  is isolated in [`src/lib/xotelo.ts`](src/lib/xotelo.ts) and can be swapped
  for another provider without touching the dashboard, database, or insights.


Operational notes, including how to rotate credentials, are in [`docs/OPERATIONS.md`](docs/OPERATIONS.md).
