# FerroCAD app — published browser shell

Deploys the FerroCAD browser shell at **https://ferrocad.github.io/app/**.

This repository holds no source and **builds nothing**. On a `v*` tag,
[`ferrocad/ferrocad`](https://github.com/ferrocad/ferrocad)'s release workflow rebuilds
the shell and replaces the rolling `web-latest` release asset
(`ferrocad-web.tar.gz`). `.github/workflows/pages.yml` downloads that asset and deploys
it.

## When it refreshes

- **Nightly** at 05:17 UTC, to pick up the latest `web-latest` asset.
- **On a push to this repository** (for example, a workflow change).
- **Manually:** *Actions → Pages → Run workflow*.
- A `repository_dispatch` of type `ferrocad-main` is accepted for an optional
  token-based hook later. None is configured, so **no secrets are required**.

## One-time setup

Settings → Pages → Source: **GitHub Actions**.

## Source of truth

`ferrocad/ferrocad`'s `release.yml` `web` job runs
`crates/ferrocad_web_gpui/run.sh --build-only` on a `v*` tag, packages `www/` as
`ferrocad-web.tar.gz`, and publishes it to the rolling `web-latest` release. Nothing is
compiled here.
