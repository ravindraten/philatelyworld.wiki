# Repository Structure

```
philatelyworld/
├── .github/workflows/test.yml   CI: Selenium suite on every push and PR
├── docs/                        ← the entire published website (GitHub Pages root)
│   ├── index.html               catalogue + blog + announcements (single page)
│   ├── all_announcements.html   announcement index and search
│   ├── giveaway.html
│   ├── 404.html
│   ├── data.js                  catalogue data (147 stamps)
│   ├── blog.js                  blog card data (78 posts)
│   ├── script.js                all site behaviour
│   ├── style.css                all site styling
│   ├── generate_previews.js     builds docs/item/*/ and sitemap.xml
│   ├── sitemap.xml              generated — do not hand-edit
│   ├── robots.txt
│   ├── _headers                 cache rules (see note below)
│   ├── CNAME                    philatelyworld.in
│   ├── item/<RN code>/index.html  generated OG/share pages
│   ├── blog/                    blog posts + the album library page
│   ├── announcement/            announcement posts (1.html … 7.html)
│   ├── AlbumDesigner/           albumeasy.html, auto-album.html
│   ├── images/
│   └── test_philately.py        the Selenium suite
├── scripts/                     maintenance scripts (not deployed)
├── blog/                        empty legacy directory
├── requirements.txt             pytest, selenium, webdriver-manager, pytest-html
├── pytest.ini                   addopts = -n auto --dist loadfile, testpaths = docs
├── README.md
├── IMAGE_OPTIMIZATIONS.md
├── ads.txt
└── LICENSE                      MIT
```

## Files that matter most

| File | Role |
|---|---|
| `docs/data.js` | The catalogue. Exposes a global `stamps` array; one object per listing. |
| `docs/blog.js` | Exposes a global `blogPosts` array; one object per blog card. |
| `docs/script.js` | Renders both grids, filtering, search, lightbox, currency, modals, deep links. |
| `docs/index.html` | Markup for every panel on the homepage, plus all `<meta>`/JSON-LD for the site. |
| `docs/style.css` | Every component, including the donate QR modal used site-wide. |
| `docs/test_philately.py` | 45 Selenium tests covering catalogue, blog, announcements and designer pages. |

## How the homepage is wired

`index.html` loads, in order:

```html
<script defer src="data.js?v=20260415"></script>
<script defer src="blog.js?v=20260415"></script>
<script defer src="script.js?v=20261026"></script>
```

`script.js` reads the globals `stamps` and `blogPosts` directly — there is no fetch and no module system. If a data file fails to load, the grid is empty and the console shows `stamps is not defined`.

At the top of `script.js` sits the `CONFIG` object, which controls the site's behaviour switches:

| Key | Effect |
|---|---|
| `whatsappNumber` | number used by the enquiry links |
| `baseImgPath` | CDN root for stamp images |
| `showAnnouncement` | show or hide the announcement carousel |
| `showPromo` | show or hide the sidebar promo card |
| `showSoldOut` | show or hide the *Sold Out* filter tab |
| `eurRate`, `apiURL`, `wuAdjustment` | INR→EUR conversion: live rate from `open.er-api.com`, with the hardcoded rate as fallback and a 2% spread |

## URL parameters the homepage understands

| Parameter | Values | Behaviour |
|---|---|---|
| `?item=` | an `RN` code, e.g. `RN4205` | shows only that listing, rewritten meta tags for sharing |
| `?tab=` | `all`, `available`, `sold`, `blog`, `sale` | selects the initial filter |
| `?q=` | free text | kept in sync with the search box |

`filterStamps()` matches the search term against `name`, `country` and `desc`.

## `_headers`

`docs/_headers` lists cache rules (`Cache-Control: immutable` for assets, `no-cache` for HTML). It is only honoured by hosts that read that file — Netlify and Cloudflare Pages. **GitHub Pages ignores it**, which is why HTML references versioned script URLs (`?v=YYYYMMDD`) for cache-busting instead.

## Where the content does *not* live

- Stamp and blog photos: `https://filedn.eu/lbu0dswNxxUBjQKg0kNdmLu/philatelyworld-images/…`
- Album PDFs: the same CDN, under `albums/<Country>/`

The repo stores paths, never binaries, so the site stays small and Pages deploy times stay short.
