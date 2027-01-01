# 225 Pounds of Bad Intentions — tracker (BI-001)

Public progress tracker for a 168 → 225 lb weight-gain goal. It's a progressive web app (installable via "Add to Home Screen") that GitHub Pages hosts for free. Weight, sleep and steps flow in daily from Apple Health (Renpho scale + Apple Watch). Mood, medication checks, workouts and food are logged in the app.

**This folder is a complete repo root.** Copy its contents into a new `bad-intentions-tracker` repository (SOP Step 1) and everything lands where the SOP expects. GitHub only runs workflows from the repo root's `.github/`, so the workflow does nothing while this folder sits inside another repo.

Preview with sample data: open `docs/index.html?demo`, or `https://<you>.github.io/bad-intentions-tracker/?demo` once Pages is live.

## Layout

```
docs/                     GitHub Pages site (Settings → Pages → main, /docs)
  index.html              page
  app.js                  charts, tooltips, milestones, score, latest badge, owner log + sync
  style.css               styling (light + dark)
  facts.json              sourced science-tooltip pool (BI-002)
  manifest.json, sw.js    PWA install + offline
  icons/                  192, 512 PNG + SVG
  data/                   public copy of the data. Written by the workflow, don't edit.
data/
  health-data.json        weight / sleep / steps by day (written by automation)
  manual-log.json         owner log: am1, am2, pm, workout, mood, nutrition
scripts/
  hae.mjs                 Health Auto Export → daily values
  ingest.mjs              merge an export into data/health-data.json
  publish.mjs             data/ → docs/data/ (log reduced to public fields)
endpoint/
  worker.js, wrangler.toml   Health Auto Export receiving endpoint (BI-005)
.github/workflows/sync-health-data.yml
```

## Setup after copying into the new repo

1. **Pages:** Settings → Pages → Deploy from a branch → `main` / `/docs`.
2. **Edit config** at the top of `docs/app.js`. `startDate` is 2026-10-04 and `goalDate` is 2027-07-08. If either is null, it falls back to the first data day, plus enough weeks to gain 57 lb at 2 lb/week.
3. **Workflow permissions:** Settings → Actions → General → Workflow permissions → "Read and write".
4. **Receiving endpoint (Cloudflare Workers free tier):**
   ```sh
   cd endpoint
   # set GITHUB_OWNER / GITHUB_REPO in wrangler.toml first
   npx wrangler secret put SHARED_SECRET   # any long random string
   npx wrangler secret put GITHUB_TOKEN    # fine-grained PAT: this repo only, Contents read/write
   npx wrangler deploy
   ```
5. **Health Auto Export app:** create a REST API automation.
   - URL: the worker's URL. Format: JSON. Header: `X-Tracker-Key: <SHARED_SECRET>`.
   - Metrics: Weight, Sleep Analysis, Step Count. Time grouping: Day.
   - Schedule: daily, in the morning after the weigh-in and the overnight sleep sync.
**Free alternative to steps 4–5 (in use):** an iOS Shortcut runs every morning, reads today's weight, last night's sleep and yesterday's steps from Apple Health, and POSTs them straight to GitHub's `repository_dispatch` API. It sends event type `health-data` with `client_payload` `{ weight, sleep_minutes, steps }` (dates are filled in server-side from America/New_York; `date`/`steps_date` may be sent to override). It authenticates with a fine-grained PAT (this repo only, Contents read/write) stored in the shortcut. No Cloudflare worker or paid app is needed.

**Public vs owner view:** everyone who opens the site sees the read-only progress page. The **Log today** button only appears in a browser that once opened the site with `?owner`. Add `?view` to preview the public page on your own device.

6. **Owner logging on your phone:** open the site once with `?owner` at the end of the URL. A "Log today" button appears, on that device only. Under *Sync settings*, enter the owner, the repo and a fine-grained PAT (this repo only, Contents read/write). Entries save on the phone first and commit to `data/manual-log.json` when online.

Data flow: phone → worker → `repository_dispatch` → workflow merges into `data/health-data.json` → `publish.mjs` → `docs/data/` → site. A log commit triggers the same workflow (push to `data/**`). A daily cron re-publishes as a safety net.

## Privacy (check before going live, per Step 5)

- Medication checks are stored as `am1`, `am2`, `pm`. No drug names exist anywhere in the code or data.
- The public site (`docs/data/manual-log.json`) only gets mood, a **count** of checks, and two booleans: workout done, food logged. Food text and individual checks are never rendered.
- `data/manual-log.json` still holds the food text and per-check values. In a public repo, anyone can read that raw file. To keep food text private, make the repo private (Pages on a private repo needs a paid plan), or keep nutrition text out of the log.
- The site's "owner mode" only hides UI; it is not a lock. The real write protection is the token, which lives only in your phone's browser storage and in the worker's secrets.

## Built vs. still open

| Item | Status |
| --- | --- |
| Hero: weight, days remaining, 168–225 bar colored per milestone, milestone name | Built |
| Trend charts: weight (gaps interpolated, centered 7-day smoothing, no missing-day markers), sleep, steps, mood smileys (red 1 → green 10), one shared hover | Built |
| Science tooltips | Built, with 22 cited facts from *ADHD 2.0*, *Linking Nutrition to Mental Health*, *Glute Lab* (sleep, protein, gain calories, cardio) and *The Ministry of Healing*. The sleep-deprivation/catabolic-state research the SOP mentions is **not** in those books, so it still needs a sourced entry in `docs/facts.json`. **BI-002 partially done.** |
| Latest badge only (unlocks on the highest actual weigh-in, matching the milestone shown; shows what unlocks next) | Built |
| Weekly points + streak | Built. 100 pts/week: sleep 24, eating enough 24, medication 24, weight gain 14, exercise 14 (`POINTS` in `app.js`). Eating enough = estimated kcal vs a 3,500 kcal/day target. |
| Uphill-battle framing | Built |
| Manual log: 3 neutral checks, mood 1–10 smiley, food box, workout | Built (workout checkbox added so the Exercise score has an input) |
| Calorie estimates from food text | Built (BI-004). `docs/calories.js` reads notes like "4 eggs, 2 cups oatmeal" against `docs/foods.json`: 65 common foods from USDA FoodData Central SR Legacy (kcal per 100 g + USDA portion weights, FDC ID kept per food). Unmatched items are listed, never guessed. Daily kcal feeds the "Eating enough" score (target 3,500). |
| Health Auto Export → GitHub endpoint | Built (`endpoint/`), **not yet deployed or tested against a live export.** **BI-005: verify** |
| Native app stores | **BI-006 open** |
