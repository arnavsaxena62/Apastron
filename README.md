# Apastron

A playground for data science in astronomy — and for general exploration and curiosity.

This is a growing collection of experiments: poking at public datasets, visualizing patterns, testing ideas, and following whatever seems interesting at the time. Some threads turn into a proper analysis, others are just a plot and a question. Nothing here is meant to be a finished result.

**Live site:** https://arnavsaxena62.github.io/Apastron/

**Source:** https://github.com/arnavsaxena62/Apastron

## Build and preview locally

```bash
jupyter-book build --html
python -m http.server 8000 --directory _build/html --bind 0.0.0.0
```

Then open http://localhost:8000.
