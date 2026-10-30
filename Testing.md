# Testing

The suite is Selenium driving real Chrome against a local copy of the site. 45 tests cover the catalogue, filters, currency, lightbox, sale and shipping badges, announcements, blog tab and both designer pages.

## Run it

```bash
# terminal 1 — serve the repository root
cd philatelyworld
python3 -m http.server 5500

# terminal 2 — one-time setup, then run
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

pytest -n auto docs/test_philately.py     # full suite, parallel
pytest docs/test_philately.py -k sale     # one area
pytest docs/test_philately.py -n 0 -x     # serial, stop on first failure
```

Expected result on a clean checkout: **41 passed, 4 skipped in about 40 seconds**.

`pytest.ini` already sets `-n auto --dist loadfile` and `testpaths = docs`, so a bare `pytest` from the root behaves the same as the explicit command.

## Why the server must serve the repo root

`docs/test_philately.py` hardcodes one URL:

```python
URL = "http://localhost:5500/docs/index.html"
```

Every test derives its target from it with `URL.replace("index.html", "...")`. If you serve `docs/` itself, that path is `/docs/docs/index.html` and every test times out on the first `driver.get`.

## Skips are expected

Four tests don't run, by design:

| Test | Why |
|---|---|
| `test_qr_modal_copy` | the BHIM icon it clicks was replaced with a Facebook link by request; the modal it targeted no longer exists on the homepage |
| `test_promo_visibility_on_scroll_desktop_tablet` | `CONFIG.showPromo` is `false` |
| `test_announcement_carousel_limit` | the carousel was removed |
| Two data-dependent tests | they call `pytest.skip()` when the current data has no on-sale stamps or no `blogUrl` stamps — they run automatically once such data exists |

A skip count that stays at these four means everything else passed.

## Requirements

`requirements.txt`: `pytest`, `pytest-xdist`, `selenium`, `webdriver-manager`, `pytest-html`.

The driver comes from `webdriver-manager`, which downloads a matching ChromeDriver on first run — that needs network access and a Chrome install. The fixture runs headless (`--headless=new`, `--no-sandbox`, `--window-size=1920,1080`) and is module-scoped, so all tests in a file share one browser.

## CI

[`.github/workflows/test.yml`](../blob/main/.github/workflows/test.yml) runs on every push and pull request:

1. Python 3.9, `pip install -r requirements.txt`;
2. `python -m http.server 5500` from the repository root, then waits for `/docs/index.html` to return 200;
3. `pytest -n auto --html=report.html` with output forwarded to the job summary and the HTML report uploaded as an artifact;
4. the same suite again, silently, purely to produce the exit code that fails the job.

Because step 3 uses `|| true` and step 4 doesn't, a failing test fails the build even though the pretty report is always produced.

## What the suite does not cover

The **news desk** (`docs/philatelic-news.html`) is not exercised by Selenium. It renders from `docs/news.json` at runtime, so its content changes every few hours and would make assertions brittle. Test it by hand using the checklist in [[Philatelic-News]] — cards render, search narrows the list, the source filter matches the sidebar counts, **Load more** adds cards, refresh reloads the feed, and the 390px layout has no horizontal scroll.

The album designer pages have smoke coverage, but the album download list itself is checked manually.

## Writing a test

- Use the shared `driver` fixture; don't construct a driver in the test.
- Navigate with `driver.get(URL)` or `URL.replace("index.html", "blog/my-post.html")`.
- Prefer waits over sleeps: `WebDriverWait(driver, 10).until(EC.visibility_of_element_located(...))`.
- Interactions that may be covered by overlays work better via `driver.execute_script("arguments[0].click();", el)` — the existing tests do this consistently.
- Assert against data you can derive from the page (`stamps`, `blogPosts`) rather than hardcoding counts that change every week.
- Restore `driver.set_window_size(1920, 1080)` if a test changes the viewport, since the fixture is shared.

## Troubleshooting

| Symptom | Cause |
|---|---|
| Every test times out on the first page load | server not running, or started from `docs/` |
| `session not created` / ChromeDriver mismatch | let `webdriver-manager` re-download; make sure Chrome is installed |
| Tests pass locally but fail in CI on a title assertion | the page's real `<title>` changed — fix the assertion to match the page, never the other way round |
| `pytest` collects nothing | running outside the repo root, or the venv is missing `pytest-xdist` (`-n auto` in `addopts` will error without it) |
