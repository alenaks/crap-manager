# Slop Manager

A small browser game about keeping AI requests moving. Reassign machines between models, keep the queues from filling up, and meet ten nerdy sloth personalities, each with one signature accessory and computing hardware growing from bits to AI accelerators.

Ten levels with one progression. Request Lab lets you build your own traffic scenario and watch model traffic and its total live.

## Play

https://slopmanager.dev/

The game is public and requires no account or installation. You can also open `index.html` directly in a browser. The complete game and favicon are contained in that file.

## Deployments

Cloudflare Pages project: `slop-manager`.

- Repository: `alenaks/slop-manager`.
- Production branch: `main`; automatic production deployments are enabled.
- Framework: None.
- Build command: blank (plain static HTML).
- Build output directory: `.` (repository root).
- Custom domain: `slopmanager.dev`; Cloudflare manages DNS and HTTPS.
- Cloudflare Web Analytics: enabled through Pages > Metrics, automatically injected during deployment.
- Static hosting only; no Pages Functions, databases, Workers bindings, or paid add-ons are needed.

For future updates, edit `index.html`, commit, and push to `main`. Cloudflare builds and publishes the new version automatically. Inspect deployment status and roll back if needed in Workers & Pages > slop-manager > Deployments.

The original GitHub Pages site at https://alenaks.github.io/slop-manager/ remains available. Cloudflare's default project hostname is https://slop-manager.pages.dev/.

## Saved progress

Progress and Request Lab scenarios stay in browser local storage. Keep the existing `kir-traffic-levels-*` and `kir-request-lab-*` keys when updating the game. Deployments on the same origin preserve those saves. Browsers isolate storage by origin, so saves from GitHub Pages, pages.dev, local files, or a different browser do not automatically transfer to `slopmanager.dev`. Nothing in this deployment clears the previous saves.

## Chips and round upgrades

Winning level N earns 10 × N chips the first time its chip reward is claimed, then N chips on subsequent wins. Losses earn nothing. The wallet and reward claims save alongside existing local progress. Players with older saves can still claim their first chip reward for each level.

A spare machine starts at 8 + 2 × (N − 1) chips, increasing by 4 for each machine bought in the current round. Six extra queue slots start at 3 + (N − 1) chips, increasing by 2 for each upgrade to that model in the current round (up to 96 slots). Purchases are available before starting, while running, and while paused. They expire on restarting, replaying, switching levels, or reloading; spent chips are not refunded. Reset game clears both progress and the chip wallet. Request Lab remains independent of the campaign economy.

## Purchase regression checks

Run `node tests/chips.cjs` (no dependencies). This covers rewards, repeat claims, prices, affordability, saved balances, round-only upgrades, queue limits, selection preservation, and stable purchase contents across repeated renders.

For browser verification, press and hold each purchase button for 200–350 ms before releasing, before starting and while running or paused. Each press must buy exactly once; also check Enter/Space, insufficient-balance messages, and dragging the new spare machine. The game must not rebuild a purchase button's contents on every animation render: replacing a pressed child can cancel a real click.
