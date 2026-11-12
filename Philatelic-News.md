# Philatelic News

`docs/philatelic-news.html` is a news desk for the site. It lists recent headlines from established philatelic publishers with a thumbnail, source, relative time and a short excerpt. Every story links to the original article in a new tab.

It is linked from three places on the homepage: the **Philatelic News →** link in the top bar, the globe icon in the header icon row, and the footer.

Live page: https://philatelyworld.in/philatelic-news.html

## What the page does

- **Aggregated feed** — up to 120 stories, newest first, capped at 12 per source.
- **Search** — filters titles, excerpts and source names as you type.
- **Source filter** — dropdown and clickable source list in the sidebar, with counts.
- **Load more** — 18 cards at a time.
- **Refresh** — re-fetches `news.json` without a full page reload.
- **Sidebar** — about text, source list, the four newest cards from `blog.js`, and a shop link.
- **Responsive** — two-column desktop layout; the sidebar stacks below the feed under 980px.

Headlines and excerpts stay the property of their publishers. The page attributes every card and links to the original article.

## Files

| File | Role |
|---|---|
| `docs/philatelic-news.html` | The page: markup, page-specific CSS, SEO tags and sidebar. |
| `docs/news.js` | Fetches `news.json`, renders cards, powers search/filter/load-more/refresh. |
| `docs/news.json` | Generated snapshot of the feed. Do not hand-edit. |
| `docs/images/news-placeholder.svg` | Local fallback image for stories whose feed has no usable image. |
| `scripts/fetch_philatelic_news.py` | Fetches and merges the RSS/Atom feeds, then writes `news.json`. |
| `.github/workflows/refresh-philatelic-news.yml` | Scheduled refresh every three hours. |

## Data flow

```text
RSS/Atom feeds
      │
      ▼
scripts/fetch_philatelic_news.py   (parallel fetch, parse, dedupe, cap)
      │
      ▼
docs/news.json                     (committed snapshot)
      │
      ▼
docs/news.js  ──►  docs/philatelic-news.html
```

1. The fetcher downloads every configured feed in parallel.
2. Each item is normalised to `title`, `url`, `description`, `image`, `source`, `source_url` and `published` (UTC ISO-8601).
3. Images come from `media:thumbnail`, `media:content`, `enclosure` or the first `<img>` in the item body. HTTP image URLs are upgraded to HTTPS. Feeds often advertise tiny crops, so the fetcher asks for a larger variant: Blogger size segments become `w800`, Jetpack/Photon `resize=` widths become 768, and WordPress `-300x200` thumbnails are swapped for the site's 768px variant when it exists. Feeds with leading whitespace before the `<?xml` declaration are handled by stripping those characters before parsing.
4. Items are deduplicated by URL, capped at 12 per source and 204 overall, then sorted newest first.
5. The page fetches the JSON at runtime with `cache: 'no-store'`; the refresh button adds a `?t=` timestamp.
6. The GitHub Action commits `docs/news.json` only when the items or source list actually changed.

## Refresh locally

```bash
python3 scripts/fetch_philatelic_news.py
```

The script has no pip dependencies. It uses `certifi` when installed and otherwise falls back to the system CA bundle. For hosts that block Python's TLS fingerprint, it retries the request with `curl`.

Run it from the repository root. It writes `docs/news.json` and prints one line per feed plus a summary. A failed feed is reported but does not stop the run; the remaining feeds are still written.

When the feed content has not changed, the script keeps the existing file (including its `generated_at`) so the scheduled Action does not create empty commits.

## Sources

The source list is the `SOURCES` constant at the top of `scripts/fetch_philatelic_news.py`:

```python
SOURCES = [
    {"name": "Canadian Stamp News", "home": "https://canadianstampnews.com/", "url": "https://canadianstampnews.com/feed/"},
    # ...
]
```

Current active sources (18):

| Source | Feed |
|---|---|
| Canadian Stamp News | `https://canadianstampnews.com/feed/` |
| Commonwealth Stamps | `http://commonwealthstampsopinion.blogspot.com/feeds/posts/default?alt=rss` |
| MB's Stamps of India | `https://mbstamps.blogspot.com/feeds/posts/default?alt=rss` |
| Rainbow Stamp Club | `https://rainbowstampclub.blogspot.com/feeds/posts/default?alt=rss` |
| Philaquely Moi | `http://philaquelymoi.blogspot.com/feeds/posts/default?alt=rss` |
| Europa Stamps | `https://europa-stamps.blogspot.com/feeds/posts/default?alt=rss` |
| Wayne Youngblood's Substack | `https://wayneyoungblood.substack.com/feed` |
| Gulfmann Stamps Collection | `https://gulfmanncollection.blogspot.com/feeds/posts/default?alt=rss` |
| Classic Latin America | `https://classiclatinamerica.com/feed/` |
| The Philatelist | `https://the-philatelist.com/feed/` |
| Barbados Stamps | `https://www.barbadosstamps.co.uk/feed/` |
| cddstamps on stamps | `http://cddstamps.blogspot.com/feeds/posts/default?alt=rss` |
| **FEPA News** | `https://fepanews.com/feed/` |
| **Linn's Stamp News** | JSON API: `https://www.linns.com/api/content/article/list` |
| **Poczta Polska** | HTML scrape: `https://www.poczta-polska.pl/en/dla-ciebie/filatelistyka/nowosci/znaczki/` |
| **Philatelicly** | `https://www.philatelicly.com/feed/` |
| **MaltaPost News** | HTML scrape + detail fetch: `https://www.maltapost.com/latest-news` |
| **Press Information Bureau (India)** | Keyword-filtered scrape + detail fetch: `https://www.pib.gov.in/AllRelease.aspx?reg=48&lang=1` |

Current total: 18 sources, 120–200 items (up to 12 per source, capped at 204 overall).

`Stamp Digest` is also configured (`https://stampdigest.in/feed/`) but currently answers with a Cloudflare 403 challenge. It contributes 0 stories while that lasts; the page only shows sources that actually returned items.

### Add a source

1. Add one dict to `SOURCES` with `name`, `home` and `url` (or `kind` for Linn's / Poczta).
2. Run `python3 scripts/fetch_philatelic_news.py`.
3. Check the output and the page.
4. Commit the script and the regenerated `news.json`.

Keep `name` stable — it is the value stored on every item and used by the source filter.

### Remove a source

Delete its entry from `SOURCES`, run the script, and commit both files. Existing items from that source disappear on the next successful run.

### Source kinds

- **`rss`** (default) — a standard RSS/Atom feed URL. The fetcher downloads and parses it as XML.
- **`linns`** — Linn's has no RSS; the script sends a JSON POST to `https://www.linns.com/api/content/article/list`.
- **`html`** — server-rendered article grids. Poczta Polska:
  `<article class="card">` blocks on the new-issues page. MaltaPost:
  `archive_*` table rows on `/latest-news` (parser: `maltapost`), whose
  newest 12 detail pages are also fetched for a paragraph and an image.
  Press Information Bureau: session-cookie fetch of `AllRelease.aspx`
  (reg=48, English) plus the Ministry of Communications listing
  (`Minid=24`) for each regional PIB bureau, so India Post circle
  stories appear too. English titles filtered by keyword
  (`philat|stamp|postal|postage|postcard|post office|dak bhawan`),
  broad postal words in postal-ministry sections, `adalat` titles
  excluded, and detail pages for body text and `static.pib.gov.in`
  images (parser: `pib`).

## Automation

[`refresh-philatelic-news.yml`](../blob/main/.github/workflows/refresh-philatelic-news.yml):

- Runs on `schedule` (`23 */3 * * *` — roughly every three hours) and on `workflow_dispatch`.
- Has `contents: write`, checks out the default branch, runs the script and commits `docs/news.json` as `github-actions[bot]`.
- Is restricted to `ravindraten/philatelyworld`, so forks do not try to push.
- Exits cleanly when `git diff` shows no change.

If branch protection blocks the bot's push, either allow GitHub Actions to bypass it for this workflow or run the script locally and open a normal PR.

## Caching

- `docs/_headers` marks `/philatelic-news.html` and `/news.json` as `no-cache`, but **GitHub Pages ignores `_headers`**. That file matters only on Netlify/Cloudflare-style hosts.
- On GitHub Pages, HTML and JSON are still subject to Pages' default cache (around ten minutes). The page's `fetch` uses `cache: 'no-store'`, and the refresh button adds a unique query string, so an open tab can always pull the latest snapshot.
- `news.js` is referenced with a manual version: `news.js?v=20261030`. Bump that string whenever the script changes.

## SEO

`philatelic-news.html` carries its own canonical URL, Open Graph/Twitter tags and a `CollectionPage` JSON-LD block. `docs/generate_previews.js` adds it to `docs/sitemap.xml` with `changefreq: hourly` and the `news.json` date as `lastmod`, so regenerating the sitemap keeps the entry.

The story cards are rendered client-side from `news.json`, so the article list itself is not in the initial HTML. For a news aggregator that is acceptable; if organic search traffic to individual headlines becomes important, pre-render the first page of cards into the HTML (or generate static story pages) so crawlers see them without executing JavaScript.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| “News is temporarily unavailable” | The page was opened via `file://` (fetch is blocked), `news.json` is missing, or the JSON is invalid. Serve over HTTP and check the Network tab. |
| Some sources are missing | Their feed failed during the last run. Run the script and read the summary; one bad feed does not abort the others. |
| Stamp Digest never appears | Cloudflare returns 403 to the fetcher. It will return automatically if the challenge lets the request through. |
| Cards show the placeholder image | The feed had no usable image, or its image URL was filtered (tracking pixel, emoji, gravatar). That is expected. |
| New source never appears | Check the spelling of `name`, the feed URL, and that the script actually returned items for it. `MAX_PER_SOURCE` and `MAX_ITEMS` still apply. |
| “Updated” time stays old | The fetcher preserves `generated_at` when the content has not changed. This is intentional. |
| Local refresh does nothing | The page may have loaded an old `news.json`; click the refresh button, or hard-reload the tab. |

## Testing the page manually

The Selenium suite does not cover the news page yet. A quick manual pass:

1. Open `/docs/philatelic-news.html` from a root-served local copy.
2. Confirm cards render and the hero shows a story count.
3. Search for `Christmas`; the list should narrow and the status line should say “matching …”.
4. Choose a source in the dropdown; the card count should match the sidebar count.
5. Click the first card and a source in the sidebar; both should filter correctly.
6. Press **Load more** and confirm another 18 cards appear.
7. Click refresh; the timestamp should update or the existing list should remain.
8. Check the page at 390px wide — no horizontal scroll, and the card image moves above the text.

Related: [[Repository-Structure]], [[Deployment]], [[Adding-Blog-Posts]].
