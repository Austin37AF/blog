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

Repo Settings → Pages → Source: **GitHub Actions**. For a custom domain, add
`docs/CNAME` containing the domain and point a DNS CNAME at `austin37af.github.io`.
