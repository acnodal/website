# acnodal.io

Source for the Acnodal website (https://acnodal.io).

Static site built with [Hugo](https://gohugo.io), deployed to GitHub Pages.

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

Output lands in `public/`. Page weight is well under 100 KB.

## Deploy

Pushes to `main` trigger `.github/workflows/deploy.yml`, which builds the site
and publishes it to GitHub Pages via `actions/deploy-pages@v4`. No secrets are
needed — GitHub Pages auth is handled by the `id-token` permission.

Custom domain `acnodal.io` is preserved across deploys by `static/CNAME` (Hugo
copies this to `public/CNAME` at build time).

## Layout

```
hugo.toml                       site config (baseURL, GA ID, params)
content/_index.md               front-matter only
layouts/
  _default/baseof.html          page skeleton
  index.html                    the 1-page body
  404.html
  partials/                     head, analytics, etc.
assets/css/main.css             handwritten CSS (piped + fingerprinted)
static/
  images/                       brand assets, favicons
  CNAME                         GitHub Pages custom-domain marker
.github/workflows/deploy.yml    CI deploy on push to main
```

## DNS

DNS for `acnodal.io` is at Google Cloud DNS. Records:

| Record | Type  | Value                                      |
| ------ | ----- | ------------------------------------------ |
| `@`    | A     | `185.199.108.153`                          |
| `@`    | A     | `185.199.109.153`                          |
| `@`    | A     | `185.199.110.153`                          |
| `@`    | A     | `185.199.111.153`                          |
| `www`  | CNAME | `acnodal.github.io.`                       |

GitHub Pages auto-redirects `www.acnodal.io` → `acnodal.io` and provisions a
Let's Encrypt certificate once DNS points correctly.
