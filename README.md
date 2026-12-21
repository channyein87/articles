# Fieldnotes

A personal reading journal for technology and engineering: original, plain-language articles distilled from research papers and ideas worth sharing.

**Reading promise:** most articles target a 3–5 minute read. Each article links to its original source and is a summary or interpretation, not a replacement for the source.

## Read

- [Borg, Omega, and Kubernetes: the ideas behind the orchestration revolution](articles/borg-omega-kubernetes.html) — a five-minute explanation of the design lessons behind Kubernetes.

## Site

The site is a lightweight, static HTML/CSS publication hosted on GitHub Pages. It has no JavaScript framework, build-time package dependencies, analytics, or client-side tracking.

After merging to `main`, configure **Settings → Pages → Build and deployment → Source → GitHub Actions** if it is not already selected. The workflow in `.github/workflows/pages.yml` validates the expected files and deploys the site.

## Editorial and accessibility standard

Every article must follow these rules:

1. **Structure and navigation:** one descriptive H1, correctly nested H2/H3 headings, a skip link, semantic landmarks, and descriptive navigation labels.
2. **Readable writing:** plain language, short paragraphs, logical sequencing, and a stated reading-time target. Explain specialist terms on first use.
3. **Accessible visuals:** meaningful diagrams include an accessible title and description (or equivalent alt text); decorative visuals are hidden from assistive technology. Never put essential meaning only in an image.
4. **Accessible tables:** use only when a table is the clearest format; include a caption and proper column/row headers. Prefer lists for simple comparisons.
5. **Descriptive links:** link text names the destination or action. Avoid “click here” and unexplained raw URLs.
6. **Consistent language:** use the same term for the same concept, and keep labels, formatting, and article metadata consistent.
7. **Responsive and motion-aware:** support narrow screens, visible keyboard focus, sufficient contrast, and reduced-motion preferences.

## Adding an article

- Add a standalone HTML file under `articles/`.
- Link it from `index.html` with a title, topic, and realistic reading time.
- Reuse `assets/site.css` and the article-page structure.
- Include a source note with full attribution and a descriptive link to the original.
- Check keyboard navigation, heading order, diagram descriptions, mobile layout, and reading time before publishing.
