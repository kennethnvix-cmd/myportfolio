# Your Name | Personal Web Portfolio

A responsive personal portfolio built for **CIT 240: Open Source Programming** (Final Capstone, Option 1: Vanilla Web Stack). It uses only HTML5, CSS3, and vanilla JavaScript, with no frameworks or build step, and is deployed with GitHub Pages.

**Live site:** https://your-username.github.io/portfolio/

## Features

- **Semantic HTML5:** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>`, plus a skip link and ARIA labels for accessibility and SEO.
- **Responsive CSS3:** Flexbox and Grid layouts, CSS custom properties, a mobile-first approach, and media queries at 700px and 900px.
- **Vanilla JavaScript:**
  - responsive mobile navigation menu (keyboard accessible, closes with `Esc`)
  - smooth scrolling with active-section highlighting
  - light/dark theme toggle that remembers your choice
  - project filter (All, Capstone, Analytics, Web)
- **Respects user preferences:** honors `prefers-color-scheme` and `prefers-reduced-motion`.

## Project structure

```
portfolio/
├── index.html      # Main landing page & section anchors
├── style.css       # Custom styles, CSS variables & media queries
├── script.js       # Navigation toggle, theme, filter & DOM manipulation
├── README.md       # Project documentation & setup instructions
└── assets/
    ├── profile.jpg    # Profile photo
    ├── project1.jpg   # Senior Citizen Records System screenshot
    ├── project2.svg   # Placeholder: replace with a real screenshot
    └── project3.svg   # Placeholder: replace with a real screenshot
```

## Run locally

No installation is needed.

```bash
git clone https://github.com/your-username/portfolio.git
cd portfolio
# open index.html in your browser, or serve it:
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Customize it

Search the project for these placeholders and replace them:

| Placeholder | Where |
|---|---|
| `Your Name`, `YN` | `index.html` (title, header, hero, footer) |
| `your-username` | GitHub, LinkedIn, and project links in `index.html` and this README |
| `you@example.com` | Contact section in `index.html` |
| `assets/project2.svg`, `assets/project3.svg` | Swap for real screenshots (update the `src` in `index.html`) |
| Skills lists | `#skills` section: keep only what you can demonstrate |

## Deploy to GitHub Pages

1. **Initialize Git:** `git init`, then `git add .`, then `git commit -m "feat: initial portfolio build"`.
2. **Create a public repository** on GitHub, named `<username>.github.io` (user site) or `portfolio` (project site).
3. **Push your code:** `git remote add origin <repo-url>`, then `git branch -M main`, then `git push -u origin main`.
4. **Enable Pages:** repository **Settings → Pages**, under *Build and deployment* choose **Deploy from a branch**, select branch `main` and folder `/ (root)`, then **Save**.
5. **Verify:** wait 1-2 minutes, then open `https://<username>.github.io/` (or `/portfolio/`).

## Browser support

Current versions of Chrome, Firefox, Safari, and Edge.

## License

Course project for CIT 240. Reuse the structure freely, but replace the personal content with your own.
