# Research Blog

Quarto blog deployed at https://abhiamishra.github.io/research/

## Quick Reference

### New Post
1. `mkdir posts/my-post-name`
2. Create `posts/my-post-name/index.qmd`:
```yaml
---
title: "Title"
author: "Abhi"
date: "2026-06-17"
categories: [python, topic]
---
```
3. Write markdown + Python code blocks using ```` ```{python} ````

### Local Preview
```
quarto preview
```
Live-reloads at localhost. Stop with Ctrl+C.

### Publish
```
quarto render
git add .
git commit -m "new post"
git push
```
GitHub Actions auto-deploys to `gh-pages`. Takes ~2 min.

## Project Structure
```
_quarto.yml          # Site config (title, navbar, theme, freeze)
index.qmd            # Home / post listing page
about.qmd            # About page
posts/               # All posts live here
  post-name/
    index.qmd        # Post content (markdown + python)
_freeze/             # Cached Python output (MUST be committed)
_site/               # Build output (gitignored)
.github/workflows/   # CI publish workflow
```

## Important Rules
- **Always commit `_freeze/`** — CI has no Python env, it relies on frozen output
- **Always run `quarto render` before committing** if you changed a Python post — this updates `_freeze/`
- `_site/` is gitignored — don't commit it
- Site is served from `/research/` subpath — use relative links in posts, not absolute paths from `/`

## Config
- Theme: cosmo (light) / darkly (dark) with toggle
- Python execution with `freeze: auto`
- Site URL: https://abhiamishra.github.io/research/
