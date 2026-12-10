# Slop Manager

A small browser game about keeping AI requests moving. Reassign machines between models, keep the queues from filling up, and meet a sloth climbing the corporate ladder from clueless intern to supreme slop deity, with computing hardware growing from bits to AI accelerators.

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
