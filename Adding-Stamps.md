# Adding Stamps

Every listing on the site comes from one object in the `stamps` array in [`docs/data.js`](../blob/main/docs/data.js). There is no database and no admin panel.

## The listing object

```js
{
    name: "Collection of stamp sheetlets on theme cartoons. Total 15 sheets.",
    country: "Germany",
    year: "<b>Year</b>: 2022-2026",
    priceINR: 18000,
    isSoldOut: false,
    freeTrackedShipping: true,
    freeLetterPostShipping: false,
    folder: "D145",
    imageCount: 15,
    desc: "<b>RN4204: Collection of stamp sheetlets on theme cartoons.</b> Please check the photos."
}
```

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes | Card title; also matched by search |
| `country` | string | yes | Shown on the card and used to group/filter; matched by search |
| `year` | string (HTML) | yes | Kept as HTML, e.g. `<b>Year</b>: 1880-1900` |
| `priceINR` | number | yes | Base price in rupees; EUR is derived from it |
| `isSoldOut` | boolean | yes | Drives the grey *Sold Out* badge and the *Sold Out* filter |
| `freeTrackedShipping` | boolean | yes | Green truck badge, "Free Tracked Shipping" |
| `freeLetterPostShipping` | boolean | yes | Blue envelope badge, "Free Letter Post" |
| `folder` | string | unless `images` | Folder name on the CDN holding `1.jpg`, `2.jpg`, … |
| `imageCount` | number | unless `images` | How many numbered images exist in that folder |
| `desc` | string | yes | Description; **must contain an `RN` code** (see below) |
| `images` | string \| string[] | no | Explicit image URLs, overriding `folder`/`imageCount` |
| `onSale` | boolean | no | Shows the pulsing *On Sale* badge and sale pricing |
| `salePriceINR` | number | with `onSale` | Discounted price; the original is struck through |
| `blogUrl` | string | no | Adds a blog indicator on the card that links to that post |
| `extension` | string | no | Image file extension when not `jpg` |

Two stamps use `images` instead of `folder`; the rest use `folder` + `imageCount`.

## The RN code is mandatory

`desc` must contain an `RN` number (`RN4205`, `RN4135`, …). It is the listing's identity:

- `node docs/generate_previews.js` **silently skips** any stamp whose `desc` has no `RN\d+` match — no preview page, no sitemap entry.
- Sharing links use it: `https://philatelyworld.in/?item=RN4205` and `https://philatelyworld.in/item/RN4205/`.
- Sorts and shares elsewhere in the codebase reference it, so keep it stable once published.

## Promoting a stamp as "on sale"

```js
onSale: true,
salePriceINR: 12000
```

Only mark available stamps (`isSoldOut: false`). The sale filter in the header, the struck-through price, the currency conversion and the social preview text (`ON SALE: ₹12000 (was ₹18000)`) all follow automatically. Details: [SALE_FEATURE.md](../blob/main/docs/SALE_FEATURE.md).

## Shipping badges

Both flags are independent, share the top-right corner, and no listing currently sets both. The *Sold Out* badge takes precedence. Details: [SHIPPING_FEATURES.md](../blob/main/docs/SHIPPING_FEATURES.md).

## Images

1. Create the folder on the CDN under
   `https://filedn.eu/lbu0dswNxxUBjQKg0kNdmLu/philatelyworld-images/images/<folder>/`
   and upload `1.jpg` … `N.jpg`.
2. Set `folder` and `imageCount` to match.
3. The first image doubles as the social preview image.

To use a completely different image, set `images` to a URL string or an array of URLs — `images` wins over `folder`.

To override only the **share** image while keeping the gallery as it is, drop an `og.jpg`/`og.png`/`og.webp` into `docs/item/<RN>/` and rerun the generator: it reads the file's real dimensions and points the OG tags at it.

## Steps

1. Add the object to `docs/data.js`. The array runs roughly newest-first (it opens at `RN4205`), so put a new listing near the top.
2. Run the generator from the repository root:
   ```bash
   node docs/generate_previews.js
   ```
   It rebuilds `docs/item/<RN>/index.html` for every stamp and regenerates `docs/sitemap.xml`.
3. Bump the `data.js` version query in `docs/index.html` (e.g. `?v=20260415` → today's date) so returning visitors get the new data.
4. Commit `data.js`, the new `docs/item/<RN>/` folder and `sitemap.xml` together.
5. Open http://localhost:5500/docs/index.html and check the card, the lightbox, the price in both currencies and the share preview.
6. Run the suite: `pytest -n auto docs/test_philately.py` — see [[Testing]].

## Editing or removing a listing

- Edit the object in place and rerun the generator. The preview page is overwritten.
- Deleting a listing does **not** delete `docs/item/<RN>/` — remove that folder by hand, or its sitemap entry will linger, then rerun the generator.
- Marking something sold is preferred over deleting it: `isSoldOut: true` keeps it out of the default view but keeps existing shared links alive.
