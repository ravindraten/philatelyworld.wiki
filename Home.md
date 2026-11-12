# Philately World Wiki

Documentation for the [Philately World](https://philatelyworld.in) website — a static stamp catalogue, blog, news desk and free album-page library.

- **Live site:** https://philatelyworld.in
- **Repository:** https://github.com/ravindraten/philatelyworld
- **Hosting:** GitHub Pages, publishing the `docs/` folder on `main`
- **License:** MIT

## What this project is

Four things share one static site:

| Surface | What it is | Where it lives |
|---|---|---|
| Catalogue | 149 stamp listings with photos, prices, sale and shipping badges | `docs/data.js` + `docs/script.js` |
| Blog | 79 posts, listed newest first | `docs/blog/` + `docs/blog.js` |
| News desk | Up to 120 recent headlines from 12 philatelic feeds | `docs/philatelic-news.html` + `docs/news.json` |
| Album library | 456 free AlbumEasy album PDFs across 117 countries | `docs/blog/free-albumeasy-album-pages-by-country.html` + `scripts/albumeasy_albums.csv` |

There is no build step and no framework. Pages are plain HTML that load their data files and scripts; the same files are served by GitHub Pages exactly as they sit in the repo.

## 60-second local run

```bash
git clone https://github.com/ravindraten/philatelyworld.git
cd philatelyworld
python3 -m http.server 5500
```

Then open http://localhost:5500/docs/index.html

The news desk is at http://localhost:5500/docs/philatelic-news.html.

Serve the **repository root**, not `docs/` — the test suite and the generated item pages both expect `/docs/...` in the path.

## Pages

- [[Getting-Started]] — clone, serve, install test dependencies
- [[Repository-Structure]] — what every folder and data file is for
- [[Adding-Stamps]] — add or edit a catalogue listing
- [[Adding-Blog-Posts]] — publish a post and wire up its SEO
- [[Philatelic-News]] — the aggregated news desk, its feeds and its scheduled refresh
- [[Philatelic-Exhibitions]] — the upcoming-exhibitions calendar page
- [[Album-Pages-and-Designer]] — the AlbumEasy library and the two designer pages
- [[Testing]] — run the Selenium suite and understand the skips
- [[Deployment]] — GitHub Pages, caching, sitemap and the release checklist

## Ground rules

1. **Images are not in this repo.** Every photo is on the `filedn.eu` CDN; `data.js` only stores a folder name. See [[Adding-Stamps]].
2. **Two data files drive the whole catalogue.** Editing `data.js` or `blog.js` changes the homepage, the blog tab and the search results at once.
3. **Generated files are committed.** `docs/item/*/index.html` and `docs/sitemap.xml` are produced by `node docs/generate_previews.js` and must be committed alongside the data change that caused them.
4. **Cache-busting is manual.** Scripts are referenced as `script.js?v=YYYYMMDD`; bump the query string when you change the file.
5. **News is a generated snapshot.** `docs/news.json` is written by `scripts/fetch_philatelic_news.py` and refreshed by a scheduled Action. Edit the source list in the script, not the JSON.
