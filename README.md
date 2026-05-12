# acnodal.io

Source for the Acnodal website (https://www.acnodal.io).

Static site built with [Hugo](https://gohugo.io), deployed to Cloudflare Workers
via the Static Assets binding.

## Local development

```sh
hugo server
```

Open http://localhost:1313. The Google Analytics tag is gated on
`hugo.IsProduction`, so it does **not** fire in dev. To preview with analytics,
run `hugo server --environment production`.

## Production build

```sh
hugo --minify --gc
```

Output lands in `public/`. Page weight should be well under 100 KB.

## Deploy

Pushes to `main` trigger `.github/workflows/deploy.yml`, which builds and runs
`wrangler deploy`. Requires two repo secrets:

- `CLOUDFLARE_API_TOKEN` — token with *Workers Scripts: Edit* permission.
- `CLOUDFLARE_ACCOUNT_ID` — the Cloudflare account ID.

The Worker is named `acnodal-website` (see `wrangler.toml`). Custom domain is
attached via the Cloudflare dashboard.

For manual deploys from a developer machine:

```sh
hugo --minify --gc
npx wrangler deploy
```

## Layout

```
hugo.toml                       site config
content/_index.md               front-matter only
layouts/
  _default/baseof.html          page skeleton
  index.html                    the 1-page body
  404.html
  partials/                     head, analytics, etc.
assets/css/main.css             handwritten CSS (piped + fingerprinted)
static/images/                  brand assets, favicons
wrangler.toml                   Cloudflare Workers config
.github/workflows/deploy.yml    CI deploy on push to main
```
