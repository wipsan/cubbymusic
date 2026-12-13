# CUBBY

Static site for cubbymusic.com. It deploys from the repository root (`index.html`, `styles.css`, `assets/`) with no build step.

Asset paths are relative, so the same files render at `https://wipsan.github.io/cubbymusic/` and, once DNS is ready, at `https://www.cubbymusic.com/`. There is no `CNAME` file yet.

## Preview

```bash
python3 -m http.server 8000
```

Then open `http://127.0.0.1:8000/`.

## GitHub Pages

In the repository settings, set Pages to deploy from the `main` branch, folder `/` (root). `.nojekyll` is included so Pages serves the files as they are.
