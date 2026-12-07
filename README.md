# blog

Personal blog built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/)
and its [blog plugin](https://squidfunk.github.io/mkdocs-material/plugins/blog/),
deployed to GitHub Pages by `.github/workflows/deploy.yml` on every push to `main`.

## Local preview

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/mkdocs serve
```

## New post

Add `docs/blog/posts/<slug>.md` with front matter:

```yaml
---
date: 2026-12-04
authors: [austin]
categories: [Conferences]
draft: true   # remove to publish
---
```

Drafts show in `mkdocs serve` but are excluded from the deployed build.

## First-time setup

Repo Settings → Pages → Source: **GitHub Actions**.

The site is served at `blog.cyborgcomputing.net`. DNS (CNAME `blog` → `austin37af.github.io`)
is managed in [Austin37AF/infrastructure](https://github.com/Austin37AF/infrastructure)
(`porkbun/` stack). The custom domain itself is set in Settings → Pages → Custom domain; with
Actions-based deploys no `CNAME` file is needed. Keep `site_url` in `mkdocs.yml` in sync.
