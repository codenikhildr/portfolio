# Nikhil D R — Portfolio

Static single-page portfolio. No build step, no dependencies — just open `index.html`.

## Files
- `index.html` — markup & content
- `styles.css` — theme tokens, layout, responsive rules
- `script.js` — theme toggle, project filtering, scroll reveal

## Run locally
Just double-click `index.html`, or:

```powershell
# from D:\portfolio
python -m http.server 8000
# then open http://localhost:8000
```

## Deploy
**GitHub Pages**
1. Create a repo, push these three files to `main`.
2. Settings → Pages → Source: `main` / root.

**Vercel / Netlify**
- Drag the folder onto the dashboard. Framework: "Other / Static".

**Cloudflare Pages**
- Connect repo, leave build command empty, output dir = `/`.

## Edit content
All content lives in `index.html` — sections are clearly commented (`<!-- HERO -->`, `<!-- PROJECTS -->`, etc.). Add a new project by copying an `<article class="project">` block and setting `data-tags` to any of: `work`, `personal`, `active`.

Add a new filter chip:
1. Add a `<button class="filter" data-filter="newtag">…</button>` in the filter bar.
2. Tag projects with `data-tags="… newtag"`.

## Theme
- Defaults to dark; toggle persists in `localStorage`.
- Customize colors in `styles.css` under `:root` and `[data-theme="light"]`.
