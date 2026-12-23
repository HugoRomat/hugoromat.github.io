# Hugo Romat — Personal Website

An engineering portfolio for **Hugo Romat**, AI engineer and tech lead at Microsoft Research. Static HTML/CSS/JS — no build step required to deploy.

The design is compact and quiet: a soft pastel gradient backdrop, Manrope type, small
uppercase eyebrows, and white cards with inset media. All content, copy, and code here are Hugo's own.

## Structure

```
index.html              # Homepage: intro plus a few featured items per section
work.html               # Products and research prototypes, with links
journey.html            # The three journey chapters in full
publications.html       # Full publication list with PDFs and BibTeX
styles.css              # All styling
script.js               # Cite popovers, copy-to-clipboard, smooth scroll, old-link redirects
robots.txt              # Search-engine crawling rules and sitemap location
sitemap.xml             # Search-engine sitemap for the site
assets/
  hugo.png              # Portrait (Open Graph image)
  hugo-400.jpg          # Optimized portrait served to browsers
  favicon.svg           # "HR" favicon
  logos/                # Institution logos (placeholders): microsoft, eth, inria, ensc, laval
  media/                # Local animated project previews
  pubs/                 # Publication thumbnails (<pub-id>.jpg)
  pdfs/                 # Publication PDFs (<pub-id>.pdf)
fonts/                   # Self-hosted Manrope fonts
```

Images and project GIFs are served locally; rendering the page does not
depend on external media hosts or Google Fonts. External profile and publication
links remain unchanged.

## Run locally

```powershell
python -m http.server 8099
# then open http://localhost:8099/
```

## Replace the placeholder assets

The site works immediately, but swap these for the real thing:

| File | What to drop in |
| --- | --- |
| `assets/hugo-400.jpg` | Portrait shown in the hero (`assets/hugo.png` is used for social previews). |
| `assets/logos/*.svg` | Official institution logos (keep the same filenames, or update the `src`s). |

Profile photo and paper thumbnails are picked up automatically when present;
until then the site shows tasteful placeholders.

## Update the profile links

The hero in `index.html` links to GitHub, LinkedIn, email, and Google Scholar. DBLP and ACM
are linked from the intro of `publications.html`.

## Journey

`journey.html` has three chapters (`#area-ai`, `#area-ink`, `#area-data`). Each has
My work, a media strip, In products, and Key papers (linking to `publications.html#pub-<id>`,
which highlights the paper). Old `/#pub-<id>` and `/#area-<id>` links redirect to the
right page. The homepage shows a short card for each chapter.

## Publications

The publication list is hand-authored directly in `publications.html` (the year-grouped
`<ol class="pub-list">` blocks inside the `#research` section). To add, edit, or
remove a paper, edit that HTML by hand. Each entry carries its own authors, venue label,
optional award badge (`<span class="award">…</span>`), DOI/arXiv links, and BibTeX block.
Each entry also has a `.pub-thumb` image from `assets/pubs/` and, when available, a PDF
link to `assets/pdfs/<pub-id>.pdf`, where `<pub-id>` is the `<li>` id without `pub-`.

## Deploy

The site is deployed with GitHub Pages at <https://hugoromat.github.io/>. Push to the
default branch and enable Pages from the branch root. If the deployment URL changes,
also update the canonical and Open Graph URLs in `index.html`, plus `robots.txt` and
`sitemap.xml`.
