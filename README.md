# ShiftKal — landing page

Marketing site for **ShiftKal**, served at **https://shift-mate.xboostapp.io**.
Built with Next.js (App Router) as a **static export** and deployed to Cloudflare Pages.

This lives on its own branch (`web/landing`) — it contains only the website, not
the iOS app.

## Pages

- `/` — home (hero, how it works, features, privacy, pricing, FAQ)
- `/privacy/` — Privacy Policy
- `/terms/` — Terms of Use
- `/support/` — Support + data-deletion request

## Develop

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # static export → ./out
```

## Deploy

Hosted on **Cloudflare Pages** (project `shift-rota-landing-page`, custom domain
`rota.xboostapp.io`). Pushing to `main` builds automatically:

- Build command: `npm run build` · Output: `out` · Env: `NODE_VERSION=20`
- Every other branch gets a preview URL on `*.shift-rota-landing-page.pages.dev`.
- `/guides`, `/tools`, `/compare` and `/_seo/*` on this domain are served by the
  seo-engine Worker (XboostiOS/seo-engine), not by this repo.

## Before going live — fill these in

- **App Store URL** — `app/components/chrome.js`, `APP_STORE_URL` (currently `#get`).
- **Postal address** — `[POSTAL ADDRESS]` in `app/privacy/page.js`.
- **AI provider name** — `[FILL: AI provider name]` in `app/privacy/page.js`.
- **Governing law** — `[JURISDICTION]` in `app/terms/page.js`.

The social share image (1200×630) is generated at build from `app/opengraph-image.js`
using `next/og`. Because GitHub Pages serves by file extension, `scripts/postbuild-og.mjs`
copies the exported image to `opengraph-image.png` and rewrites the `og:image` URLs so
scrapers get an `image/png` response.

Screenshots in `public/shots/` are captured from the iOS Simulator; replace or add
as the app evolves.
