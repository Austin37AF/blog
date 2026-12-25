# AGENTS.md — `Austin37AF/blog`

Guidance for AI coding agents working in Austin Mills's public MkDocs Material blog (`blog.cyborgcomputing.net`, deployed to GitHub Pages on push to `main`).

## Permissions & Guardrails

### Allowed Autonomously
- Read files, inspect git history, and check PR/CI status (`gh pr status`, `gh pr checks`).
- Build and validate locally (when `.venv` is available):
  ```bash
  .venv/bin/mkdocs build --strict
  ```
- Create feature branches off `origin/main`, draft or edit posts and pages, push feature branches, and open PRs (which publish private previews at `https://blog-dev.cyborgcomputing.net/pr-<N>/`).

### Ask First (Explicit User Approval Required)
- Merging any PR to `main` (merging publishes immediately to the public GitHub Pages site `https://blog.cyborgcomputing.net/`).
- Removing `draft: true` from a post to publish it publicly.
- Changing `mkdocs.yml` site metadata (`site_url`, `categories_allowed`, theme) or `.github/workflows/`.

### Hard Bans (Never Do)
- Never push directly to `main` or force-push shared branches.
- Never publish secrets, internal-only credentials, private personal details, or sensitive internal homelab details to this **public** repository. Sanitize hostnames, IPs, emails, and configs before including examples.
- Never commit a `CNAME` file manually unless explicitly requested (GitHub Actions Pages deploy manages the custom domain, and DNS is managed in `Austin37AF/infrastructure`).
- Never include `#` comment lines inside copy-pasteable shell snippets intended for interactive zsh.

## Content & Publishing Best Practices

- **New Posts:** Add posts under `docs/blog/posts/<slug>.md` with valid front matter:
  ```yaml
  ---
  date: YYYY-MM-DD
  authors: [austin]
  categories: [Kubernetes]
  draft: true
  ---
  ```
- **Allowed Categories:** Stick to `categories_allowed` in `mkdocs.yml` (`Conferences`, `Kubernetes`, `AWS`, `Open Source`, `Nix`, `Infrastructure`).
- **Drafts by Default:** Mark newly drafted posts with `draft: true` until the author explicitly approves publication.
- **Cross-Repo Boundary:** Internal homelab runbooks and private topology belong in `Austin37AF/docs` (`docs.cyborgcomputing.net`), not here. If mentioning homelab tooling like `heimdall`, describe it at a public-safe level without exposing private endpoints or secrets.
- **Validation Before PR:** Verify `mkdocs build --strict` passes with no broken links or invalid categories, and check the PR preview build before asking to merge.
