# Showcase site (GitHub Pages)

A single static page — no build step, no dependencies — that presents the platform with real
screenshots from the UAT runs.

- `index.html` — the page (inline CSS + tiny JS for copy buttons)
- `assets/` — copies of curated screenshots from `docs/assets/screenshots/`

## Published copy

This folder is mirrored to the public repository **`whiteSoulX/voip-saas-live`** and served by
GitHub Pages at:

**https://whitesoulx.github.io/voip-saas-live/**

(GitHub Pages for a private repository needs a paid plan, hence the small public mirror that
contains only this page and its screenshots.)

## Update the live page

```bash
# from the repo root, after editing site/
tmp="$(mktemp -d)"
cp -r site/. "$tmp"/
cd "$tmp"
git init -b main
git add -A && git commit -m "Update showcase site"
git remote add origin https://github.com/whiteSoulX/voip-saas-live.git
git push -f origin main
```

GitHub Pages redeploys `main` automatically within a minute.

## Preview locally

```bash
cd site && python3 -m http.server 8080   # then open http://localhost:8080/
```
