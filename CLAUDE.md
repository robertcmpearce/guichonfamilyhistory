# CLAUDE.md — Guichon Family History Website

Redesigned, self-contained version of https://guichonfamilyhistory.ca (old site was on
RAMP CMS). Informational only: **no news, no events, no login** — these were removed
deliberately; do not add them back.

## Architecture

Pure static site: plain HTML + CSS, **no build step, no JS framework, no server code**.
The only JavaScript is the inline mobile-menu toggle on the nav button. Keep it that way
unless asked otherwise.

- 7 pages at the root: `index`, `about`, `historic-correspondence`, `ranch-documents`,
  `photo-albums`, `reunion-1993`, `publications` (.html)
- `css/style.css` — the entire design system, shared by all pages
- `documents/` — the historical archive itself (correspondence, publications,
  reunion-1993, photos). These are the site's reason to exist: **hosted locally**,
  downloaded from RAMP cloud storage 2026-07-23. Never replace them with external links.
- `assets/thumbs/` — preview images for document cards

## Critical convention: duplicated header/footer

The masthead, `<header>` (topbar + nav) and `<footer>` blocks are **copy-pasted into
all 7 HTML files**. Any change to the menu, masthead, or footer must be applied to
every page. The only per-page differences are: `aria-current="page"` on the active
link, and dropdown hrefs that become same-page anchors (`#bill-of-sale` vs
`historic-correspondence.html#bill-of-sale`) on their own page.

## Logo & masthead

- `assets/logo.png` — the family logo (arched "GUICHON FAMILY HISTORY" over a roots
  motif; navy + gold, transparent background). Shown in the `.masthead` band — a
  parchment strip above the dark sticky nav on every page, linking home. The nav bar
  itself has **no text brand**; don't put the full-color logo on dark backgrounds
  (its navy lettering disappears).
- `assets/favicon.png` — roots-only crop of the logo, linked in every page `<head>`.
- Source file: `~/Downloads/Gemini_Generated_Image_kb14zxkb14zxkb14-2.png` (trimmed
  via PIL; white/transparent margins removed). Regenerate favicon by cropping the
  bottom ~38% of the trimmed logo.
- The homepage hero h1 is deliberately *not* "Guichon Family History" — the logo
  directly above already says that.

## Design system ("pioneer west")

- Palette via CSS variables in `:root`: parchment/paper backgrounds, `--ink` (near-black
  brown), `--leather`, `--rust` (accent/links), `--pine` (interior page heroes),
  `--gold` (rules, hover). Don't introduce colors outside these variables.
- Type: Playfair Display (display) + Lora (body), loaded from Google Fonts in each page's
  `<head>`.
- Signature details: double-rule borders (`border: … double var(--gold)`), small-caps
  letter-spaced "kicker" labels, ❦ fleuron ornaments, subtle SVG paper-grain texture on
  `body`, framed images (`.frame`), document cards (`.doc-card`) with sepia-tinted
  thumbnails.
- Breakpoints: 960px (2-col grids) and 640px (1-col, hamburger nav).

## Adding a document

1. Put the file in the right `documents/` subfolder (kebab-case filename).
2. Generate a card thumbnail into `assets/thumbs/`:
   - PDF: `qlmanage -t -s 800 -o assets/thumbs file.pdf` (then rename `x.pdf.png` → `x.png`)
   - Image: `sips -Z 600 source --out assets/thumbs/x.png`
3. Copy an existing `.doc-card` block on the relevant page; update meta/title/blurb,
   View/Download hrefs, and alt text.
4. If it warrants a nav dropdown entry, add it to the nav **on all 7 pages**.

## Known gaps (inherited from the old site — placeholders, not bugs)

- Ranch Documents: old site's section was empty; page is a "collection in progress".
- 1993 reunion invitation + photos, and the two family-tree pages ("Family of Laurent
  and Pèronne" / "Family of Joseph and Josephine"): links were broken (`http://`)
  placeholders on the old site; noted as "coming" on the new pages.
- Content contact: carolyn@guichonfamilyhistory.ca (used in notices and footer).

## Preview & deploy

- Preview: `python3 -m http.server 8471` from the repo root → http://localhost:8471
- Repo: https://github.com/robertcmpearce/guichonfamilyhistory (branch `main`)
- Deploy: any static host (GitHub Pages / Netlify / Cloudflare Pages); site is fully
  relative-pathed, works from a subpath. Domain guichonfamilyhistory.ca not yet pointed
  at the new site.
