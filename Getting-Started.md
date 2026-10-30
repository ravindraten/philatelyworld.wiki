# Getting Started

## Requirements

| Tool | Version | Needed for |
|---|---|---|
| Git | any | cloning |
| Python | 3.9+ | local server, test suite |
| Node.js | 18+ | the helper scripts in `scripts/` and `docs/generate_previews.js` |
| Google Chrome | current | Selenium tests only |

Nothing is installed globally for the site itself — it is static HTML, CSS and vanilla JavaScript.

## Clone and serve

```bash
git clone https://github.com/ravindraten/philatelyworld.git
cd philatelyworld
python3 -m http.server 5500
```

Open http://localhost:5500/docs/index.html.

> **Serve the repository root, not `docs/`.** GitHub Pages publishes `docs/` as the site root, but the test suite hardcodes `http://localhost:5500/docs/index.html` and the generated preview pages link back to `/docs/...`. Serving the root keeps both working.

If port 5500 is busy:

```bash
lsof -ti:5500 | xargs kill
```

## Useful URLs while developing

| URL | Page |
|---|---|
| `/docs/index.html` | catalogue, blog tab, announcements |
| `/docs/index.html?tab=blog` | opens straight to the blog tab |
| `/docs/index.html?tab=sale` | sale-only view |
| `/docs/index.html?item=RN4205` | deep link to one listing (RN code from its `desc`) |
| `/docs/philatelic-news.html` | aggregated philatelic news desk |
| `/docs/all_announcements.html` | announcement index |
| `/docs/AlbumDesigner/albumeasy.html` | online album builder |
| `/docs/blog/free-albumeasy-album-pages-by-country.html` | album download library |

## Run the tests

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pytest -n auto docs/test_philately.py
```

Keep the server from the previous step running in another terminal — every test navigates to `localhost:5500`. Details and troubleshooting are in [[Testing]].

## Regenerate the derived files

After changing catalogue data:

```bash
node docs/generate_previews.js
```

This rewrites `docs/item/*/index.html` and `docs/sitemap.xml`. Commit both.

After adding a blog post:

```bash
node scripts/enhance_blog_seo.js
node scripts/optimize_blog_images.js
```

Both are idempotent — running them when nothing changed is a no-op. See [[Adding-Blog-Posts]].

To refresh the news snapshot:

```bash
python3 scripts/fetch_philatelic_news.py
```

It needs no pip packages and prints one line per feed. The scheduled Action runs it every few hours in production, so you only need this locally when testing the news page. See [[Philatelic-News]].

## Common gotchas

- **Broken images locally:** images come from `https://filedn.eu/...`; you need an internet connection, and a stamp's `folder` must exist on that CDN.
- **Stale JS after an edit:** pages reference `script.js?v=20261026`. Bump the version in `index.html` and `all_announcements.html` so browsers fetch the new file.
- **Tests fail with a timeout on `driver.get`:** the local server is not running, or it was started from inside `docs/`.
- **`pytest` finds no tests:** run it from the repository root; `pytest.ini` sets `testpaths = docs`.
