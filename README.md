# My House

A personal digital home — a single-page frontend with a cosmic, glassmorphic aesthetic.

## Run locally

```bash
# any static server
npx serve .
# or
python -m http.server 8080
```

Then open http://localhost:8080.

## Deploy to GitHub Pages

This repo ships a GitHub Actions workflow (`.github/workflows/pages.yml`) that deploys to GitHub Pages on every push to `main`.

1. Create a new repository on GitHub.
2. Push this project to `main`.
3. In the repo settings, enable **Pages → Source: GitHub Actions**.
4. The site will be live at `https://<user>.github.io/<repo>/`.

## Stack

- Vanilla HTML / CSS / JS (no build step)
- Google Fonts: Space Grotesk, Instrument Serif, JetBrains Mono
- Canvas particle field, 3D tilt cards, scroll reveals, custom cursor

## License

MIT
