# LUDKA — Neon Gift Universe (portfolio demo)

Modern responsive NFT and Telegram-inspired gifts playground built with **HTML5, CSS3 and Vanilla JavaScript**, without a build step.

## Project contents

- `index.html` — semantic layout, SEO/OG meta tags, inline SVG icon sprite.
- `style.css` — neon glass design, responsive grids, animations and focus states.
- `script.js` — 28 distinct SVG gift illustrations, UI, local demo inventory, games and storage.
- `favicon.svg` — standalone scalable favicon.
- `og-preview.svg` — original vector Open Graph preview.
- `README.md` — setup and test instructions.

## Launch locally

You can open `index.html` directly in a modern browser. All paths are relative. For more realistic hosting, run a small static server in the project folder:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

Fonts load from Google Fonts when online; the browser falls back to installed sans-serif fonts without breaking the layout. **All product art, icons and game logic are entirely local.** No NFT images, paid APIs, authentication, payment services or blockchain requests.

## Deploy to GitHub Pages

1. Go to GitHub and **create a new repository**, e.g. `ludka-neon-demo`.
2. Upload **all six files** from the archive to the **repository root**; commit to `main`. Do **not** upload only the ZIP.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**; select branch **`main`** and folder **`/(root)`**.
5. Save and open `https://YOUR_USERNAME.github.io/ludka-neon-demo/` after GitHub finishes publishing.

`index.html` links only to `./style.css`, `./script.js`, `./favicon.svg` and `./og-preview.svg` so repository subpaths work correctly. For optimal social sharing, replace the relative OG image URL with your published absolute URL after deployment.

## Features / demo behavior

- **16 original NFT + 12 original TG gift designs**, each rendered as its own inline SVG with vector paths, custom gradients and rarity glows; five rarities and separate search/filter interfaces.
- **Mint / Claim:** confirmation dialog → deduct demo-LUD → add to inventory → toast + confetti; persistent via `localStorage`.
- **Cases:** four capsules, weighted gift pools, 5.2-second horizontal carousel with easing and centered winner; result modal, toast, inventory and case history.
- **Upgrade:** select an inventory item and a higher-valued target, see chance = `max(1, min(85, round(sourcePrice/targetPrice × 85)))%`; animated progress ring and success/failure states. The source gift is always consumed; target is added only on success. History is saved locally.
- **Five additional games:** crash (cash-out), mines (safe-cell claim), roulette, clicker and random number generator. Game results use fake points only.
- **Tournament mockup, task rewards, leaderboard mockup, demo promo codes, theme/mood switch, local feedback acknowledgement, mobile navigation, accessible dialog basics.**

### Demo promo codes

- `NEON2026` → +2,000 LUD once per browser profile.
- `LUDKA` → +750 LUD once per browser profile.

The player starts with 12,000 fake LUD and two sample gifts. Reset the demo in Profile to restore the initial state.

## Important constraints

**This is a fictional local portfolio experience, not a gambling product, exchange, wallet or real NFT minting platform.** All player counts, prizes, odds, gifts and balances are invented. The site has **no real-money transactions, deposits, cash-outs, on-chain transfers, wallet connections or servers**. The "transfer" action merely removes the item from the local demo inventory. Nothing of financial value is issued.

## Maintenance / verification

- Run `node --check script.js` for JS parsing.
- Check the browser console for runtime errors.
- Verify filtering and search separately in NFT/TG; test claiming, transfer, all four case rolls, source/target upgrade validation, its successes/failures, promo codes and reset.
- Test mobile widths around 375px / 768px / 1280px and `prefers-reduced-motion`.

The source code includes comments and intentionally uses no framework/build process.
