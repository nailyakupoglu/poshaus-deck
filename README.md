# PosHaus Deck

Standalone static presentation deck. Pure HTML — no build step, no framework, no dependencies.

- `index.html` — the deck (self-contained page)
- `assets/` — images (`.jpg`/`.png`) and fonts (`assets/fonts/*.otf`)

## Local preview

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy — Cloudflare Pages

This repo is wired for **auto-deploy on every push to `main`**. In the Cloudflare
Pages dashboard, connect this GitHub repo with these settings:

| Setting                | Value        |
| ---------------------- | ------------ |
| Framework preset       | **None**     |
| Build command          | *(empty)*    |
| Build output directory | `/` (root)   |
| Root directory         | `/` (root)   |

No build command is needed — Cloudflare serves the files as-is. After the first
connection, every `git push` to `main` publishes automatically.
