# Apastron

Exploration in data science adjacent astronomy — currently recreating the Hertzsprung–Russell diagram from Gaia data.

**Live site:** https://arnavsaxena62.github.io/Apastron/

**Source:** https://github.com/arnavsaxena62/Apastron

## Build and preview locally

```bash
jupyter-book build --html
python -m http.server 8000 --directory _build/html --bind 0.0.0.0
```

Then open http://localhost:8000.
