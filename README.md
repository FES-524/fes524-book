# fes524-book

Course readings for FES 524 (Natural Resources Data Analysis), published as a [Quarto book](https://quarto.org/docs/books/).

## Building locally

```
quarto render
```

Output is written to `_book/` (not tracked in git).

## Publishing

Pushing to `main` triggers `.github/workflows/publish.yml`, which renders the book and publishes it to the `gh-pages` branch for GitHub Pages. On first push, enable Pages in the repo settings (Settings → Pages → Source: "Deploy from a branch" → `gh-pages` / `root`).
