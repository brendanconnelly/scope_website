# SCOPE Patient Health Advocates — Website

A clean, fast, static replacement for the current Wix site. No build step, no
framework — just HTML, CSS, and a little vanilla JS. That makes it cheap
(free on GitHub Pages), fast, and easy for anyone in the club to edit.

```
scopepha-website/
├── index.html      ← all page content
├── styles.css      ← all styling + the color palette (top of file)
├── script.js       ← mobile menu, scroll effects
├── assets/         ← favicon + put your photos here
└── CNAME           ← custom domain for GitHub Pages
```

## Preview it locally
Just double-click `index.html`, or run a tiny server:
```bash
cd scopepha-website
python3 -m http.server 4321
# then open http://localhost:4321
```

## Editing content
- **Text**: edit `index.html` directly — it's organized by section with comments.
- **Colors**: change the variables at the top of `styles.css` (`:root { ... }`).
- **Photos**: drop images in `assets/`, then in the Gallery section swap each
  `<figure class="gallery-item ph-1">` for
  `<figure class="gallery-item"><img src="assets/your-photo.jpg" alt="..."></figure>`.
- **Team descriptions**: the copy under "Project Teams" is placeholder — replace
  with your real descriptions.

---

## Deployment & moving off Wix — see [DEPLOY.md](DEPLOY.md)
