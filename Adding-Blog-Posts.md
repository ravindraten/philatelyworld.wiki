# Adding Blog Posts

A blog post is a self-contained HTML file in `docs/blog/` plus one entry in `docs/blog.js`. The shared `style.css` and `script.js` are **not** loaded by blog pages, so each post carries its own styles and any interactive bits.

## Steps

1. **Create the HTML file**

   `docs/blog/my-new-post.html`. Copy an existing recent post (for example [`free-albumeasy-album-pages-by-country.html`](../blob/main/docs/blog/free-albumeasy-album-pages-by-country.html)) and replace the content. Keep the full `<head>`: `<title>`, `<meta name="description">`, canonical, Open Graph and Twitter tags.

2. **Record the publish date**

   Add the filename and date to [`scripts/blog_dates.json`](../blob/main/scripts/blog_dates.json):

   ```json
   "my-new-post.html": "2026-10-29"
   ```

   The date feeds `article:published_time` and the `datePublished` in the JSON-LD. Without an entry the post still renders, but its structured data has no publication date.

3. **Normalise the SEO head**

   ```bash
   node scripts/enhance_blog_seo.js
   ```

   This script walks every `.html` file in `docs/blog/` and only adds what is missing: `og:type=article`, `og:site_name`, `canonical`, `article:published_time`, `article:author`, `twitter:card` and JSON-LD `Article` (or `CollectionPage` for the two index-style pages). It is idempotent — a second run reports 0 updates.

4. **Add responsive image attributes**

   ```bash
   node scripts/optimize_blog_images.js
   ```

   Adds `loading="lazy"`, `decoding="async"` and explicit `width`/`height` so images don't shift the layout.

5. **Add the card to `docs/blog.js`**

   ```js
   {
       name: "My new post title",
       year: "2026",
       country: "India",
       desc: "One-sentence summary shown on the card and used by search.",
       customImage: "https://filedn.eu/lbu0dswNxxUBjQKg0kNdmLu/philatelyworld-images/images/...",
       imageCount: 1,
       url: "blog/my-new-post.html",
       isBlog: true
   }
   ```

   **Insert it at the top of the array** — `blogPosts[0]` is treated as the latest post by the notification bell and the "latest blog" link. `url` is site-relative and must start with `blog/`.

6. **Bump the data version**

   In `docs/index.html`, increment the query string on the `blog.js` script tag (`?v=20260415` → today's date) so returning readers get the new card.

7. **Refresh the sitemap**

   ```bash
   node docs/generate_previews.js
   ```

   Blog URLs come from the files on disk, so a new post appears in `docs/sitemap.xml` after this run.

8. **Verify**

   - http://localhost:5500/docs/index.html?tab=blog — the card appears first, the search box matches its title and summary, and clicking it opens the post.
   - The post itself loads with correct styles, working image layout, and a shareable preview (check the meta tags with browser dev tools).

## Not every file in `docs/blog/` is a card

There are more HTML files in `docs/blog/` than entries in `docs/blog.js`. Album detail pages and internal page sets (for example the `d123-*` pages) exist as standalone pages that are linked from a post but deliberately have no card. Add an entry only when the post should appear in the blog tab.

## Writing conventions

- The blog page does not load `style.css`, so inline the CSS a post needs.
- Use the same image host as the rest of the site (`filedn.eu`) so the CDN cache stays warm.
- Internal links between posts are relative (`my-other-post.html`), links to the catalogue are absolute (`https://philatelyworld.in/?item=RN4205`).
- If the post needs a modal or lightbox, inline the script at the end of the body — see the album library page for a worked example of the donate QR modal.

## Cross-linking a post to a stamp

Set `blogUrl` on the stamp in `docs/data.js`, then rerun `node docs/generate_previews.js`. The card gets a blog indicator that deep-links to the post. Six listings currently do this.
