# Album Pages and the Album Designer

Philately World hosts two related things: a **library of ready-made album PDFs** and **two browser tools that generate album pages**.

## The album library

**Page:** [`docs/blog/free-albumeasy-album-pages-by-country.html`](../blob/main/docs/blog/free-albumeasy-album-pages-by-country.html)
**Live:** https://philatelyworld.in/blog/free-albumeasy-album-pages-by-country.html

456 albums across 117 countries, mirrored from the AlbumEasy project and sorted by country, from 47 United States albums down to single albums for Aden, Zululand and the Cocos (Keeling) Islands. Total library size is about 6 GB.

The page is **static hand-written HTML**, not generated at runtime:

- one `<section class="country" id="…">` per country, with an `<h2>` carrying the album count;
- one `<article class="album">` per PDF, holding the title, a one-line description, the author, the file size and a download link;
- a chip index at the top linking to every section by anchor;
- two "Support Philately World" cards (top and bottom) that open the donate QR modal, and the same modal opening whenever any `a.dl-link` is clicked.

The PDF still opens in a new tab as normal — the popup sits over the album page and never blocks the download.

### Adding an album

1. Upload the PDF to `https://filedn.eu/lbu0dswNxxUBjQKg0kNdmLu/philatelyworld-images/albums/<Country>/` (URL-encode spaces).
2. Add a row to [`scripts/albumeasy_albums.csv`](../blob/main/scripts/albumeasy_albums.csv) so the inventory stays complete:

   | Column | Meaning |
   |---|---|
   | `country` | display country, used for the section |
   | `title` | album title |
   | `file` | PDF filename |
   | `author` | album author, credited on the card |
   | `size_mb` | size in MB |
   | `pcloud_url` | the mirrored PDF URL |
   | `source_url` | the original AlbumEasy/SourceForge download URL |

3. Copy an existing `<article class="album">` block in the HTML, change the title, description, author, size and both the `href` and `data-file`, and bump the country's `h2-n` count and the top chip count.
4. If the country is new, add a section and a chip — the chips are alphabetical, with the topical/omnibus set last.

### Mirroring the whole library locally

[`scripts/download_albums.sh`](../blob/main/scripts/download_albums.sh) reads the CSV and downloads every PDF into per-country folders, skipping files that already exist and rejecting anything under 1 KB.

It writes to a hardcoded absolute path:

```bash
OUTPUT_DIR="/Users/ravindra/workspace/GitHub/philatelyworld/albums"
```

Change that line before running it on another machine or in CI. Albums land in `albums/<Country>/` inside the repo, which is not part of the published site.

## The two designer pages

| Page | Path | What it does |
|---|---|---|
| **AlbumEasy Online** | `docs/AlbumDesigner/albumeasy.html` | Paste or open an AlbumEasy `.txt` script, add stamp-sheet images, toggle grayscale, preview the pages and export a print-ready A4 PDF — all in the browser with jsPDF. |
| **Automated Album Designer** | `docs/AlbumDesigner/auto-album.html` | The earlier tool: set dimensions, upload images, download a PDF. |

The homepage header's **Album Designer** icon links to `albumeasy.html`. `auto-album.html` still exists and is still linked from `all_announcements.html`, but nothing on the homepage points at it.

### AlbumEasy Online specifics

- **Desktop only.** Below 1024 px (`@media (max-width: 1023px)`) the builder panes `#controls` and `#preview` are hidden and `#desktop-only` shows the "Please open AlbumEasy on a computer" notice. There is no mobile fallback by design.
- It loads jsPDF from a CDN (`cdnjs.cloudflare.com`) and uses no other dependency.
- The supported command set is listed in the page's own dialog.
- SEO head: title, description, canonical, Open Graph and Twitter tags, so shared links preview correctly.

## Relation to AlbumEasy

AlbumEasy is the upstream desktop application that produces the album PDFs in the library. AlbumEasy Online reads the same plain-text script format in the browser — `PAGE_START`, `ROW_START`, `STAMP_ADD_IMG`, `PAGE_TEXT_CENTRE`/`_LEFT`/`_RIGHT` and `PAGE_BACKGROUND_IMG` are implemented; any other command is reported as "not supported yet" in the page's error list rather than silently ignored. So a script written for the desktop tool can be pasted in and exported as A4 PDF without installing anything.
