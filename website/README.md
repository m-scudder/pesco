# PESCO website

Live at [pesco.whomayank.com](https://pesco.whomayank.com).

Homepage for PESCO: receipts to share or hide, what each partner sees, and an email box for early access.

| Path | What it is |
|---|---|
| `public/index.html` | The page: markup, styles and the receipts |
| `public/three.min.js` | three.js 0.158.0. Only the previous homepage used it |
| `public/machine.webp` | Picture from the previous homepage |
| `public/_headers` | Response headers. Search engines are blocked for now |
| `src/worker.js` | Saves early access emails |
| `migrations/` | The signups table |
| `wrangler.jsonc` | Cloudflare settings |

There is no build step. `package.json` is empty on purpose: without it, Cloudflare installs the app's packages from the folder above, and a problem there stops the site from deploying.

## Work on it

```sh
cd website
npx wrangler d1 migrations apply pesco-signups --local
npx wrangler dev
```

## Deploy

Push to `main`. Cloudflare deploys this folder: the Worker's root directory is `website`, and its build watch path is `website/*`, so changes to the app don't redeploy the site.

## See who signed up

```sh
npx wrangler d1 execute pesco-signups --remote --command "SELECT * FROM signups ORDER BY created_at DESC"
```

Or open **Storage & databases > D1 > pesco-signups** in the Cloudflare dashboard.

## Before the public launch

1. Remove the `X-Robots-Tag` line in `public/_headers` so search engines can list the page.
2. Add a privacy page that says what happens to emails.
