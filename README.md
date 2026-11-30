[![ci workflow](https://github.com/drigax/drigax.com/actions/workflows/ci.yml/badge.svg)](https://github.com/Drigax/drigax.com/actions/workflows/ci.yml)  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT) [![Dockerhub pulls](https://img.shields.io/docker/pulls/whoisdrigax/drigax_com.svg)](https://hub.docker.com/repository/docker/whoisdrigax/drigax_com/general) 


# Drigax.com

The personal site of Nicholas Barlow (nicklowbar, Drigax).

This repository holds the built site only. The React source is the sibling repository [`reactfolio-drigax`](https://github.com/Drigax/reactfolio-drigax); edit pages, copy and images there, then build into this repository.

## Components

| Part | Location | Role |
| --- | --- | --- |
| Source | `reactfolio-drigax` (Create React App) | Pages in `src/pages/`, components in `src/components/`, site copy and project list in `src/data/user.js`, images in `public/images/` |
| Built site | this repository's root | Output of `npm run build` in the source repository |
| Image | `docker/Dockerfile` | Container image with the repository root copied in |
| CI | `.github/workflows/ci.yml` | On every push, builds the image and pushes `whoisdrigax/drigax_com:latest` to Docker Hub |
| Host | `HomeServers-Admin/Carmelita/drigax_com/docker-compose.yml` | Runs the `latest` image as container `site` on the `swag` network; a Watchtower container replaces it when a new image is published |

## Layout

| Path | Contents | Source |
| --- | --- | --- |
| `index.html`, `asset-manifest.json`, `favicon.ico`, `robots.txt` | Entry page and build manifest | Generated |
| `static/js/`, `static/css/` | Bundles with content hashes in their names (`main.<hash>.js`) | Generated |
| `images/`, `videos/` | Copied from the source repository's `public/` | Generated |
| `docker/` | `Dockerfile`, `docker-compose.yml` (proxy deployment), `docker-compose-development.yml` (local preview) | Hand-written |
| `.github/`, `README.md`, `LICENSE.txt` | CI and repository files | Hand-written |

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
     --exclude=.git --exclude=.github --exclude=.vscode --exclude=docker \
     --exclude=README.md --exclude=LICENSE.txt \
     ../reactfolio-drigax/build/ ./
   ```

   `--delete` removes the old hashed bundles. Without it, `static/` keeps every previous `main.<hash>.js` and the image grows with each release.

3. Review `git status`: a normal build changes `index.html`, `asset-manifest.json` and the hashed files under `static/`, plus any images that changed.

## Testing

| Check | Command | Where |
| --- | --- | --- |
| Source builds | `npm run build` | `reactfolio-drigax` |
| Unit tests | `CI=true npm test -- --watchAll=false` | `reactfolio-drigax` |
| Built site renders | `docker compose -f docker/docker-compose-development.yml up --build`, then open `http://localhost:8080` | this repository |

The development compose file bind-mounts the repository root into the container, so a rebuilt site shows on reload without rebuilding the image. It joins the external `swag` network; create it with `docker network create swag` on a machine that lacks it.

Before pushing, load each page from the navigation bar (Home, About, Projects, Articles, Contact) and check that project logos and work-history icons load.

## Release

1. Commit the built site with a version and a summary: `vX.Y.Z <summary>` (for example `v1.2.2 add og tags to basic html site`). Bump the minor version for new content or features and the patch version for fixes.
2. Push. CI builds and pushes `whoisdrigax/drigax_com:latest`.
3. Watchtower on Carmelita pulls the new image and restarts `site`.

Every push publishes `latest`, on any branch, so push only built, reviewed output.

## Open issues

| Issue | Effect |
| --- | --- |
| No `.dockerignore` | `COPY ./` puts `docker/`, `.github/`, `LICENSE.txt` and this README into the image |
| `src/App.test.js` is the Create React App placeholder | It renders `App` without a router and fails with `useRoutes() may be used only in the context of a <Router> component` |
| `src/pages/about.jsx` references `about.jpg` | No `about.jpg` exists in the source `public/` directory, so the About page image does not load |
