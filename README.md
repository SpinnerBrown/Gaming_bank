# Gaming Bank

A phone-first web app that turns healthy meals, exercise and family time into gaming minutes. Blue, blocky pixel look. No accounts, no server, no tracking: everything is stored on the device.

## How minutes are earned

| What | Minutes |
| --- | --- |
| Healthy meal | 10 each, up to 3 a day |
| Exercise of 30+ min at moderate or vigorous effort | 30 each, up to 2 a day |
| Family time (device-free) | 1 per minute |
| Balanced day (2 meals, 1 workout, 30 min family) | whole day x 1.25 |

Unused minutes roll over up to a cap (default 180, adjustable 60 to 300). Minutes earned while the bank is full are lost. The balance never goes below 0. A bedtime warning appears when cashing in close to bedtime.

## Run it

Open `index.html` in a browser, or `python3 -m http.server` and visit http://localhost:8000.

## Host it free on GitHub Pages

1. Put `index.html` and the three icon PNGs in the repository root.
2. **Settings, Pages, Build and deployment, Source: Deploy from a branch**, branch `main`, folder `/ (root)`, Save.
3. The site appears at `https://<user>.github.io/<repo>/` in a minute or two.

(Optional) `.github/workflows/pages.yml` deploys through GitHub Actions after the tests pass; if you use it, set Source to **GitHub Actions** instead.

On an iPhone: open the site in Safari, Share, **Add to Home Screen**.

## Tests

```bash
npm test                 # unit tests for the earning engine (Node 18+)
python3 tests/e2e.py     # browser test (pip install playwright && playwright install chromium)
```

The engine lives between the `BANK-ENGINE-START` and `BANK-ENGINE-END` markers in `index.html`; the unit tests read it from there, so keep the markers.

## Data and privacy

Data lives in the browser's `localStorage` (`gamingbank:v1`, timer in `gamingbank:timer`). Clearing website data erases it. Use Settings, Backup, **Copy backup** to save a copy as text and **Restore from backup** to bring it back. Never commit a backup to a public repository.

The look is an original pixel style in blue. It is not affiliated with or endorsed by Mojang or Microsoft and uses none of their artwork. Fonts (Press Start 2P, VT323) load from Google Fonts; offline, the app falls back to a monospace font.
