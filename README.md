# Guichon Family History — Website

A redesigned, self-contained version of https://guichonfamilyhistory.ca.

## What this is

- A fully static website — plain HTML + CSS, no build step, no server code, no login.
- All historical documents are **hosted locally** in `documents/` (downloaded from the
  old site's RAMP CMS cloud storage on 2026-07-23), so the site no longer depends on
  RAMP InterActive.
- Design brief: pioneer spirit / old Canadian West — parchment, ink, leather and gold
  palette, Playfair Display + Lora typefaces — with modern, responsive UI.

## Pages

| Page | Purpose |
|---|---|
| `index.html` | Home — hero, collection overview, the two family branches |
| `about.html` | Carolyn Guichon's "About this project" text, book note |
| `historic-correspondence.html` | 1877 bill of sale, 1891/1892 legal notices, English & French letters |
| `ranch-documents.html` | Placeholder (the old site's section was empty) with contribution call-out |
| `photo-albums.html` | Photo gallery |
| `reunion-1993.html` | Harold Chisholm's reunion notes (invitation/photos noted as coming) |
| `publications.html` | Newspaper & journal articles, 1962–2009 |

## Structure

- `documents/` — the archive itself (correspondence, publications, reunion-1993, photos)
- `assets/thumbs/` — preview images for the document cards (generated with `qlmanage`/`sips`)
- `css/style.css` — the whole design system

## Previewing locally

```sh
cd ~/Documents/guichon-family-history
python3 -m http.server 8471
# open http://localhost:8471
```

## Deploying

Upload the whole folder to any static host — Netlify (drag-and-drop), GitHub Pages,
Cloudflare Pages, or the web root of any shared host — then point the
guichonfamilyhistory.ca DNS at it. No server configuration is required.
