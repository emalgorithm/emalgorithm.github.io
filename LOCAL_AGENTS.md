# Local Agent Guidelines

This file contains site-specific instructions for emalgorithm.github.io, a fork of al-folio. It extends `AGENTS.md` (upstream).

## Fork Policy

This repo is a fork of al-folio. Keep changes content-focused; minimise style/template edits to reduce merge conflicts with upstream updates. Refer to `docs/CUSTOMIZE.md` before making any theme changes.

## Upstream vs fork

Files listed in `.al-folio-overrides.yml` are gem copies with our own edits on top; the manifest names the gem file, not who wrote each line. Before calling anything upstream, check with `bundle exec al-folio upgrade overrides diff <path>` (in Docker) or `git log -S '<line>'`. Fork code is ours to change.

## Running locally

Use Docker: `docker compose up -d` → http://localhost:8080/. If Docker is down, start it.
`baseurl` is empty here, so the site is at `/`, not `/al-folio/` — ignore the upstream docs on this.

DO NOT use Ruby directly for running. If Docker is down, start it

## Pull Requests

Always use `gh pr create --repo emalgorithm/emalgorithm.github.io` — the `upstream` remote causes `gh` to resolve the wrong repo otherwise.

Squash-merge our own feature PRs; use a regular (non-squash) merge only for upstream-sync PRs, to preserve al-folio's commit history.

## Presentations

Slide files live in `assets/presentations/` and are committed as regular git objects (not LFS — GitHub Pages does not serve LFS files). Name files `{topic}_{venue}_{date}` in lowercase with underscores; HTML and PDF share the same base name. In `_data/outreach.yml`, add a `# source: <commit-url>` comment below the slide URL pointing to the exact commit that generated the slides.

## Publications

When adding custom fields to `_bibliography/papers.bib`, add them to `filtered_bibtex_keywords` in `_config.yml` unless they should intentionally appear in exported BibTeX.

## CV

Edit `assets/pdf/emanuele_rossi_cv.tex`, using `\iffullcv` for full-only content. Run `assets/pdf/build_cv.sh` to generate both PDFs. The full CV's mentoring, grants, awards, talks, service and publication sections are generated from `_data/outreach.yml`, `_bibliography/papers.bib` and `_data/citations.yml`, so update those sources rather than the generated `.tex` files. Keep the short CV to one page and update the PDF cache version in `_pages/cv.md`.
