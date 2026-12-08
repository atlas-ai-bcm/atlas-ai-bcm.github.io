# ATLAS AI Lab website

Static research-lab website for GitHub Pages. It uses semantic HTML, one shared stylesheet, and a small amount of dependency-free JavaScript.

## Preview locally

From the repository root:

```bash
python3 -m http.server 8000
```

Open the port shown by the command. If port 8000 is already occupied, use `python3 -m http.server 8765` and open `http://localhost:8765/`. Do not preview by double-clicking HTML files because directory links rely on a web server.

## Edit content

- Homepage: `index.html`
- Section pages: each folder’s `index.html`
- Tutorial landing page: `tutorials/index.html`
- Unified tutorial page with both venue details: `tutorials/index.html`
- Shared navigation/footer: `assets/js/includes.js`
- Visual system: `assets/css/site.css`
- Structured summary data: `data/site.json`

The current Agentic AI in Healthcare tutorial uses one page for both conference venues. Add any future venue details to `tutorials/index.html`, then update `data/site.json`.

## Content policy

Only publish confirmed affiliations, biographies, publications, project claims, and resource links. Team membership and leadership should follow the official Baylor College of Medicine ATLAS A.I. roster. If materials are pending, use the established availability state instead of placeholder downloads.

## Deployment

The site is compatible with GitHub Pages from the repository root and requires no build step. After review, commit changes and push to `main`; Pages should deploy the static files using the repository’s existing configuration.

## Quality checks

Before publishing, verify internal links, conference details, mobile navigation, keyboard focus, reduced-motion behavior, metadata, and any newly added external resources.
