# Deployment

## How the site is published

- **Host:** GitHub Pages
- **Source:** the `docs/` folder on `main`
- **Custom domain:** `philatelyworld.in`, declared in [`docs/CNAME`](../blob/main/docs/CNAME)
- **Build step:** none — the files in `docs/` are the site

A push to `main` is a deploy. There is no staging environment; use a local server ([[Getting-Started]]) to preview.

DNS for the apex domain is configured outside this repo. If you ever move hosts, keep `docs/CNAME` in sync with the DNS record, or GitHub Pages will keep serving on the old domain.

## CI gates the merge

[`.github/workflows/test.yml`](../blob/main/.github/workflows/test.yml) runs the full Selenium suite on every push and pull request. A red run means something on a page no longer matches what the tests expect — usually a changed `<title>`, a renamed element ID, or a filter that stopped working. Fix the page, or fix the assertion to match the intended behaviour. See [[Testing]].

## Caching

`docs/_headers` contains cache rules, but **GitHub Pages ignores that file** — it's only read by Netlify, Cloudflare Pages and similar hosts. In practice:

- HTML is served with `Cache-Control: max-age=600` (10 minutes), GitHub's default.
- JS and CSS are referenced with a manual version query: `script.js?v=20261026`, `data.js?v=20260415`, `blog.js?v=20260415`.
- So after editing `script.js`, `data.js`, `blog.js` or `style.css`, **bump the version string in `docs/index.html` and `docs/all_announcements.html`**, otherwise returning visitors keep the old file for the length of the browser cache.

## SEO and sharing artefacts

| Artefact | Produced by | Notes |
|---|---|---|
| `docs/item/<RN>/index.html` | `node docs/generate_previews.js` | One static page per stamp, carrying that listing's OG tags and redirecting humans to `/?item=RN…`. This is what makes WhatsApp/Facebook previews show the actual stamp. |
| `docs/sitemap.xml` | same script | 252 URLs: 147 item pages, 95 HTML files from `docs/blog/` (including album detail pages that aren't blog cards), 7 announcements, and the 3 core pages. Never hand-edit. |
| Blog `<head>` | `node scripts/enhance_blog_seo.js` | canonical, `og:type=article`, `article:published_time`, Twitter card, JSON-LD `Article`. Idempotent. |
| `docs/robots.txt` | hand-written | allows everything and points at the sitemap. |
| `docs/404.html` | hand-written | served by Pages for unknown paths. |
| `ads.txt` | hand-written | Google AdSense publisher line. |

Share links use the generated paths, not the query strings:

- listing: `https://philatelyworld.in/item/RN4205/`
- announcement: `https://philatelyworld.in/announcement/6/`

## Analytics

`docs/index.html` loads Google Analytics (`G-0K58TP8LVP`) and GoatCounter (`ravindraten.goatcounter.com`) asynchronously. Both are site-wide because every page either is `index.html` or links into it; blog pages carry their own analytics snippets.

## Release checklist

Before pushing to `main`:

```bash
node docs/generate_previews.js            # item pages + sitemap
node scripts/enhance_blog_seo.js          # blog heads (idempotent)
node scripts/optimize_blog_images.js      # lazy/async/dimensions (idempotent)
```

Then:

1. Bump the `?v=` query on any changed `data.js`, `blog.js`, `script.js` or `style.css` in `docs/index.html` and `docs/all_announcements.html`.
2. `git status` — make sure the regenerated `docs/item/*` folders and `sitemap.xml` are staged with the data change that caused them.
3. Run the suite locally against a root-served copy: `pytest -n auto docs/test_philately.py` (expect 41 passed, 4 skipped).
4. Push, wait for the CI run, then confirm the live page — GitHub serves the new HTML within a few minutes, and the CDN cache for a changed `?v=` file is bypassed immediately.

## Rolling back

Pages deploys from the branch tip, so rolling back means reverting the commit and pushing. Because generated files are committed, a revert restores both the data and the pages built from it — no rebuild needed.
