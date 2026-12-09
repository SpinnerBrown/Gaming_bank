# Gaming Bank: notes for working on this repo

Single-file app: `index.html` holds the CSS, markup and JS (ES5 style, one IIFE). No build step.

- Earning rules live in the pure functions between `BANK-ENGINE-START` / `BANK-ENGINE-END`. Change rules there and update `tests/bank.test.js`.
- Entry kinds in `S.log['YYYY-MM-DD']`: `food` (`healthy:true`), `ex` (`mins`, `intensity`), `fam` (`mins`, `note`), `game` (`mins`, `name`). Keep these shapes so saved data and backups keep loading.
- UI is rendered with string templates and `esc()`; clicks route through `data-act` to `act()`.
- Theme: CSS variables at the top of the `<style>` block (blue palette, pixel fonts). Pixel icons are 8x8 maps in `PIX`.
- Before finishing: `npm test`, `npm run check`, and `python3 tests/e2e.py` if Playwright is installed.
