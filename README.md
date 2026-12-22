[![ci workflow](https://github.com/drigax/drigax.com/actions/workflows/ci.yml/badge.svg)](https://github.com/Drigax/drigax.com/actions/workflows/ci.yml)  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)


# Drigax.com

The personal site of Nicholas Barlow (nicklowbar, Drigax).

This repository holds the built site only. The React source is the sibling repository [`reactfolio-drigax`](https://github.com/Drigax/reactfolio-drigax); edit pages, copy and images there, then build into this repository.

## Components

| Part | Location | Role |
| --- | --- | --- |
| Source | `reactfolio-drigax` (Create React App) | Pages in `src/pages/`, components in `src/components/`, site copy and project list in `src/data/user.js`, images in `public/images/` |
| Built site | this repository's root | Output of `npm run build` in the source repository |
| Headers | `_headers` | Cache and frame headers Cloudflare Pages applies: `/static/*` immutable for a year, `/` and `/index.html` no-cache, `X-Frame-Options: DENY` everywhere |
| CI | `.github/workflows/ci.yml` | On every push to `master`, publishes the site to the Cloudflare Pages project `drigax` with `wrangler pages deploy` |
| Hosting | Cloudflare Pages project `drigax` | Serves `drigax.com`, `www.drigax.com`, `nicklowbar.com` and `www.nicklowbar.com`; `drigax.pages.dev` is the project's own address |

## Layout

| Path | Contents | Source |
| --- | --- | --- |
| `index.html`, `asset-manifest.json`, `favicon.ico`, `robots.txt` | Entry page and build manifest | Generated |
| `static/js/`, `static/css/` | Bundles with content hashes in their names (`main.<hash>.js`) | Generated |
| `images/`, `showreel/` | Copied from the source repository's `public/` | Generated |
| `_headers`, `.github/`, `README.md`, `LICENSE.txt` | Response headers, CI and repository files | Hand-written |

Never edit generated files by hand. A change made here is lost on the next build.

## Build

1. In `reactfolio-drigax`, install dependencies and build:

   ```
   npm ci
   npm run build
   ```

2. Copy the build into this repository and delete the files from the previous build. The excludes keep the hand-written files:

   ```
   rsync -a --delete \
     --exclude=.git --exclude=.github --exclude=.vscode --exclude=_headers \
     --exclude=README.md --exclude=LICENSE.txt \
     ../reactfolio-drigax/build/ ./
   ```

   `--delete` removes the old hashed bundles. Without it, `static/` keeps every previous `main.<hash>.js` and each deploy uploads them again.

3. Review `git status`: a normal build changes `index.html`, `asset-manifest.json` and the hashed files under `static/`, plus any images that changed.

## Testing

| Check | Command | Where |
| --- | --- | --- |
| Source builds | `npm run build` | `reactfolio-drigax` |
| Unit tests | `CI=true npm test -- --watchAll=false` | `reactfolio-drigax` |
| Built site renders | `python3 -m http.server 8080`, then open `http://localhost:8080` | this repository |

The local server does not apply `_headers` or fall back to `index.html` for unknown paths; Cloudflare Pages does both.

Before pushing, load each page from the navigation bar (Home, About, Projects, Articles, Contact) and check that project logos and work-history icons load.

## Release

1. Commit the built site with a version and a summary: `vX.Y.Z <summary>` (for example `v1.2.2 add og tags to basic html site`). Bump the minor version for new content or features and the patch version for fixes.
2. Push to `master`. CI copies the site into `dist/`, leaving out `.github/`, the README and the license, and publishes it to the `drigax` Pages project. The workflow needs the repository secrets `CLOUDFLARE_API_TOKEN` (Account › Cloudflare Pages › Edit) and `CLOUDFLARE_ACCOUNT_ID`.

Pushes to other branches publish nothing.
