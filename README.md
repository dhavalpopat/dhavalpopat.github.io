# dhavalpopat.com

Personal portfolio for **Dhaval Popat**, a software engineer focused on cloud infrastructure, distributed systems, virtualization, reliability, and AI-assisted developer tooling.

## Live site

[dhavalpopat.com](https://dhavalpopat.com)

## Structure

- `index.html` — curated homepage with selected work, experience, skills, education, and contact information
- `archive.html` — earlier internships, research, academic projects, publications, and activities
- `images/dhaval/dhaval-portrait.webp` — portrait (840×1050, about 2× its display size)
- `images/dhaval/og-image.jpg` — 1200×630 social preview image for link unfurls
- `images/dhaval/favicon.svg` — site favicon
- `resume/Dhaval-Popat-Resume.pdf` — résumé linked from the nav, hero, and contact section
- `llms.txt` — plain-text profile for AI agents (keep it in sync with the homepage and résumé)
- `robots.txt` and `sitemap.xml` — crawler hints

## Design

The site is intentionally lightweight and framework-free:

- semantic HTML
- responsive CSS
- small vanilla JavaScript enhancements
- dark/light theme
- accessible keyboard interaction
- reduced-motion support
- modal project details for selected work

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

The homepage is deliberately curated around current senior-level engineering work. Earlier internships and academic projects live in the archive so they remain accessible without competing with recent Microsoft and AWS experience.

## Updating content

When adding new work:

1. Keep the homepage selective.
2. Prefer measurable impact, architecture, and ownership over long task lists.
3. Add deeper context to the Selected Work dialogs when it helps explain a project.
4. Move older or lower-priority material to `archive.html` rather than expanding the homepage indefinitely.

## Contact

- [LinkedIn](https://www.linkedin.com/in/dhavalpopat)
- [GitHub](https://github.com/dhavalpopat)
- [Email](mailto:dhavalpopat10@gmail.com)
