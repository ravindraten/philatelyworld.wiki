# Philatelic Exhibitions

A companion page to [[Philatelic-News]] listing **current and future stamp
exhibitions and fairs** from around the world, at
`docs/philatelic-exhibitions.html` — same layout, cards, search, refresh
button and load-more behaviour as the news page.

## Sources

Collected by `scripts/fetch_philatelic_exhibitions.py` into
`docs/exhibitions.json`:

| Source | Page | Parser |
|---|---|---|
| FEPA News | `https://fepanews.com/events/` | The Events Calendar `<article>` blocks; start date from the `datetime` attribute, end date from the visible `tribe-event-date-end` span (`October 31` and `15.1.2027` forms) |
| NAPEX | `https://www.napex.org/` | "NAPEX 2027 will be held June 4-6, 2027." text banner; the newest year wins |
| Queensland Stamp & Coin Show | `https://www.qldstampandcoinshow.com/planyourvisit` | `DATES:` / `VENUE:` lines on the plan-your-visit page |

Each record is normalised to `title`, `url`, `start`, `end`, `venue`,
`description`, `image`, `source` and `source_url`. Events are sorted by start
date (next one first).

## Data flow

```text
organiser event pages
      │
      ▼
scripts/fetch_philatelic_exhibitions.py
      │
      ▼
docs/exhibitions.json            (committed snapshot)
      │
      ▼
docs/exhibitions.js  ──►  docs/philatelic-exhibitions.html
```

The same scheduled workflow (`.github/workflows/refresh-philatelic-news.yml`)
refreshes both `news.json` and `exhibitions.json` every three hours and
commits only when something changed.

## Page behaviour (`docs/exhibitions.js`)

- Same card layout as the news page: thumbnail, organiser pill, date range,
  title, summary and a "View on …" link.
- Each card shows a **status chip**: *Happening now*, *Tomorrow*,
  *In N days*, *Upcoming* or *Past event*, computed from `start`/`end`
  against the visitor's clock.
- Search matches title, venue, description and organiser.
- The source dropdown filters by organiser, and events are shown oldest
  first so the next exhibition is always at the top.

## Add a source

1. Add a dict to `SOURCES` in `scripts/fetch_philatelic_exhibitions.py` with
   `name`, `home` and `url`, plus a `PARSERS` entry returning a list of the
   records above.
2. Run `python3 scripts/fetch_philatelic_exhibitions.py`.
3. Check the page locally and add the source to the table above.

## Files

| File | Role |
|---|---|
| `scripts/fetch_philatelic_exhibitions.py` | Scraper; the single point of truth for events |
| `docs/exhibitions.json` | Generated snapshot (never edit by hand) |
| `docs/philatelic-exhibitions.html` | The page |
| `docs/exhibitions.js` | Client behaviour |
| `docs/images/news-placeholder.svg` | Fallback image |
