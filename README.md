# Qiyang Han — GitHub Pages homepage

This is a static GitHub Pages homepage built from `index.html` and `style.css`.

## Files

- `index.html`: homepage content and publication list
- `style.css`: visual styling
- `img/profile_pic.jpg`: expected profile photo path
- `.nojekyll`: tells GitHub Pages to serve the static files directly without a Jekyll build

## Deploy on GitHub Pages

1. Create a repository named `royhan0611.github.io`.
2. Upload all files in this folder to the repository root.
3. Add your profile photo at `img/profile_pic.jpg`.
4. Commit and push to the `main` branch.
5. In GitHub, go to **Settings → Pages** and publish from the `main` branch, root folder, if it is not already active.

The site should appear at `https://royhan0611.github.io/` after GitHub Pages finishes deployment.

## Local preview

Open `index.html` directly in a browser, or run

```bash
python3 -m http.server 8000
```

and visit `http://localhost:8000/`.
