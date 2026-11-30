# FerroCAD app — published browser shell

Publishes the FerroCAD browser shell at **https://ferrocad.github.io/app/**.

This repository holds no source: the shell, the build recipe
(`crates/ferrocad_web_gpui/run.sh`) and the tests live in
[`ferrocad/ferrocad`](https://github.com/ferrocad/ferrocad).
`.github/workflows/pages.yml` checks that repository out, runs the same recipe a
developer runs, and deploys `www/` with GitHub Pages.

## When it refreshes

- **Nightly** at 05:17 UTC (docs publishes at 04:17).
- **On a push to this repository** (for example, a workflow change).
- **Manually:** *Actions → Pages → Run workflow*.
- A `repository_dispatch` of type `ferrocad-main` is accepted for an optional
  token-based hook later. None is configured, so **no secrets are required**.

## One-time setup

Settings → Pages → Source: **GitHub Actions**. The workflow also passes
`enablement: true`, so it can enable Pages itself.

## Requirement

`run.sh` builds the wasm module inside the pinned cross image and links the prebuilt
OCCT kernel, and it builds `--locked`. `ferrocad/ferrocad` must therefore have an
up-to-date `Cargo.lock` (the `0.1.5` bump left it stale until it is regenerated).
