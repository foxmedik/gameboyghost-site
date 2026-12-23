# gameboyghost.sh

The public site for GameBoyGhost, built with Astro and Starlight.

- Pages: `src/content/docs/`. Front page: `src/pages/index.astro`.
- Results shown on the front page: `src/data/current-status.json`. The banner text is in `src/components/StatusBanner.astro` and the detail is in `src/content/docs/status.md`; update all three together.
- Take every result from the `segments` ledger, `gbg-data/RESULTS.md`, or a certificate.

```bash
npm ci
npm run dev
npm run build
```

Use the Node version in `.nvmrc`. Pushing to `main` builds and deploys the site to Cloudflare Pages.
