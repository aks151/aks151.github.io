# Personal website

Plain static site (no build step), hosted on GitHub Pages.

- `index.html` — About page
- `reading.html` — Reading list with a topic sidebar
- `reading-list.js` — **edit this to add topics and books**
- `style.css` — styles

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Deploy on GitHub Pages

1. Push to a repo on GitHub (name it `<username>.github.io` for a root URL, or anything else for `<username>.github.io/<repo>`).
2. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`.
3. Wait a minute; the site is live.

When you buy a domain later, add it under Settings → Pages → Custom domain.
