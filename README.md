# dhavalpopat.com

Personal portfolio for **Dhaval Popat**, a software engineer focused on cloud infrastructure, distributed systems, virtualization, reliability, and AI-assisted developer tooling.

## Live site

[dhavalpopat.com](https://dhavalpopat.com)

## Structure

- `assets/site.css` — shared styles
- `index.html` — curated homepage with selected work, experience, skills, education, and contact information
- `projects.html` — Projects & Writing page: academic and personal projects, publications, and activities
- `images/dhaval/dhaval-portrait.webp` — portrait (840×1050, about 2× its display size)
- `images/dhaval/og-image.jpg` — 1200×630 social preview image for link unfurls
- `images/dhaval/favicon.svg` — site favicon (white "DP" on deep teal)
- `favicon.ico`, `apple-touch-icon.png`, `images/dhaval/favicon-32.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest` — icon fallbacks for older browsers, iOS, and Android home screens
- `llms.txt` — plain-text profile for AI agents (keep it in sync with the homepage)
- `robots.txt` and `sitemap.xml` — crawler hints

## Design

The site is intentionally lightweight and framework-free:

- semantic HTML, readable without JavaScript
- one shared stylesheet, `assets/site.css`, used by both pages
- calm, flat visual style: one accent color, no gradients, glows, or scroll animations
- project details shown on the page rather than in popups, so recruiters and crawlers see them
- light theme by default on every device, with a dark-mode toggle that remembers the visitor's choice
- accessible keyboard interaction and a skip link

There is no build step or package dependency.

## Local preview

From the repository root:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deployment

The site is hosted with GitHub Pages. Push changes to the branch configured for the site and GitHub Pages will publish them.

## Content approach

The homepage is deliberately curated around current senior-level engineering work. The full work history, including internships, is on the homepage, with older roles kept to one line. Projects, publications, and activities live on the Projects & Writing page.

## Updating content

When adding new work:

1. Keep the homepage selective.
2. Prefer measurable impact, architecture, and ownership over long task lists.
3. Keep each Selected Work card to a short paragraph plus a few facts, and show each headline number only once.
4. Keep older roles to a single line, and put projects, publications, and activities in `projects.html`.

## Contact

- [LinkedIn](https://www.linkedin.com/in/dhavalpopat)
- [GitHub](https://github.com/dhavalpopat)
- [Email](mailto:dhavalpopat10@gmail.com)
