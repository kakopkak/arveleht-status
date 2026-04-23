# Arveleht status page — Upptime scaffold

This directory is the seed of the [Upptime](https://upptime.js.org) monitor
that drives `status.arveleht.eu`. It lives here because it was easier to
version the config next to the app during Day 13 launch prep; the final
resting place is a **separate repository** so the status page survives
even if the main app is down or rolled back.

## What Upptime is

- A GitHub Actions workflow that curls a list of URLs every five minutes.
- Each probe writes a timestamped record to the repo (via `git commit`).
- A second workflow builds a public Next.js status page from those records.
- A third workflow opens a GitHub issue on every incident, closes it on
  recovery, and shows both on the public page.

No servers, no extra infra. Everything runs on the free GitHub Actions
tier; at `*/5 * * * *` cadence we burn ~288 runs/day, well under the
public-repo limit.

## Extracting into its own repo

1. Create a new repo on GitHub:
   ```sh
   gh repo create kakopkak/arveleht-status \
     --public \
     --description "Public uptime + incident history for arveleht.eu"
   ```
2. Copy this directory's contents into the new repo root:
   ```sh
   mkdir -p /tmp/arveleht-status
   cp -r status/. /tmp/arveleht-status/
   cd /tmp/arveleht-status
   git init
   git add -A
   git commit -m "chore: seed Upptime scaffold from arveleht main repo"
   git branch -M main
   git remote add origin https://github.com/kakopkak/arveleht-status.git
   git push -u origin main
   ```
3. Create a classic personal access token (PAT) with `public_repo` +
   `repo:status` scopes and add it to the `arveleht-status` repo as
   the `GH_PAT` secret. The workflows need it to commit probe data
   back into the repo.
4. Enable GitHub Pages: Settings → Pages → build from `gh-pages` branch.
5. Point DNS: add a `CNAME` record for `status.arveleht.eu` to
   `kakopkak.github.io` — the page goes live in ~5 minutes.

## Updating the URL list

Edit `.upptimerc.yml`. The `sites:` array drives everything. Add a new
route after a successful `/invoices/new` / `/api/*` rollout; remove
routes when an API goes away. Every probe run commits the new state.

## Why keep a copy in the main repo

- The config is reviewed in the same PR as the route it guards (you
  can't merge a new API without updating the probe).
- If Upptime upstream changes its action version, the main-repo CI
  surfaces the break before we copy it over.
- New contributors see the operational-honesty surface in one `ls`.

## Why this is not published automatically

Publishing means creating a new GitHub repo + a DNS record + a PAT.
All three are side-effectful, so the extraction step is deliberate
and logged rather than implicit.
