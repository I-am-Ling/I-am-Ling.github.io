# Jingling Zhang — Personal Academic Website

Static personal academic website for Jingling Zhang, rebuilt from the content and visual design of the original Wix site.

## Public site

Published with GitHub Pages:

**https://i-am-ling.github.io/**

Repository: **https://github.com/I-am-Ling/I-am-Ling.github.io**

## Run locally

Open `index.html` in any modern browser. No build step or package installation is required.

For the best local experience, serve the folder over HTTP:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

## Structure

```text
.
├── index.html
└── assets
    ├── css/styles.css
    ├── fonts/*.woff2
    └── images/*
```

- `index.html` — all page content and outgoing links
- `assets/css/styles.css` — desktop and responsive styles
- `assets/fonts/` — locally hosted typefaces used by the original design
- `assets/images/` — locally hosted image renditions from the original site

## Editing

Open `index.html` in a text editor to update text or links. Colours, spacing, typography and responsive behaviour live in `assets/css/styles.css`. All site assets are local; the page loads without third-party scripts or trackers.

## Publishing updates

```bash
git add .
git commit -m "Describe the update"
git push
```

GitHub Pages redeploys `main` automatically, usually within a minute or two.

## Migration notes

- The site was reconstructed from the rendered Wix preview because the public `wixsite.com` address was unavailable.
- Visible content and original external destinations were preserved. A few missing spaces in bibliographic text were normalised for readability.
- The original navigation item “Education Background” had no corresponding visible section or target; it currently returns to the top of the page.
- The PDF destination for the ICHEC 2025 entry is the same link stored on the original site. Check outgoing links before relying on them for publication.
