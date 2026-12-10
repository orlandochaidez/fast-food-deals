# Fast Food Deals

Standalone page for the daily verified fast-food deals drop. Sister app to
[What To Eat?](https://orlandochaidez.com/grubroulette/).

## How it works

- Single-file `index.html` (inline CSS/JS, no build step) + PWA manifest + icon.
- Deals data is **not** in this repo. The page fetches the live feed at
  `https://orlandochaidez.com/grubroulette/deals.json` (cache-busted), which the
  existing `fast-food-deals-daily` cron verifies and publishes every morning
  Sun–Fri. Schema: `{date, deals:[{chain, chainKey|null, text, appOnly, ends}]}`.
  GitHub Pages serves that file with `Access-Control-Allow-Origin: *`, so the
  cross-origin fetch works from any origin (this site, localhost, a future app).
- Features: today's date header + stale-drop warning, search, chain filter
  chips derived from the data, app-only toggle, ending-soon sort, EN/ES toggle
  (deal text stays untranslated), day/night via `prefers-color-scheme`.
- Cards for chains in What To Eat? link back to it. Note: What To Eat? has no
  URL-param deep link yet, so the link opens the app plain — a future
  `?chain=<chainKey>` param there would let these cards force-roll that chain.

## Deploy (GitHub Pages)

Repo: `orlandochaidez/fast-food-deals` (personal account, public, branch `main`).

1. Push `index.html`, `manifest.webmanifest`, `icon.svg`, `README.md` to `main`.
2. Repo → Settings → Pages → Build and deployment → Source: **Deploy from a
   branch**, Branch: **main**, folder **/ (root)** → Save.
3. Site goes live at `https://orlandochaidez.github.io/fast-food-deals/`
   (first deploy can take a few minutes).
4. Optional nicer URL later: link it from orlandochaidez.com, or point a
   subdomain (e.g. `deals.orlandochaidez.com`) at Pages with a `CNAME` file +
   DNS record. A path like `orlandochaidez.com/deals/` would instead mean
   hosting the page in the site repo — not needed to start.

No cron or data-pipeline changes needed: the morning drop keeps publishing to
the grubroulette repo and both What To Eat? and this page read it. If this
grows into the main product, publishing could move here later and What To Eat?
would read from this repo instead.

## Future: iPhone app (Capacitor)

Same recipe as the muscle app:

1. `npm init @capacitor/app` (or add Capacitor to a wrapper folder), set
   `webDir` to the folder containing `index.html`.
2. The page already fetches deals over HTTPS with an absolute URL, so it works
   unchanged inside the wrap; `manifest.webmanifest` also makes it installable
   as a PWA in the meantime (Add to Home Screen).
3. App-only upgrades when wanted: push notifications ("Whopper Wednesday is
   live") need APNs + a small server/cron sender — the daily deals cron is the
   natural trigger. Apple Developer account ($99/yr) required for App Store /
   TestFlight distribution.
