# freeaivideo.github.io

Static landing page for **AI Video** - AI video generator + 100+ free AI tools.
Served by GitHub Pages at <https://freeaivideo.github.io/>.

## Files

| File | Purpose |
|------|---------|
| `index.html` | the whole site (single page, self-contained) |
| `404.html` | custom not-found page, `noindex` |
| `robots.txt` | crawler rules + sitemap pointer |
| `sitemap.xml` | one URL, with image entry |
| `.nojekyll` | tells Pages to skip Jekyll processing (optional, safe to include) |
| `favicon.svg` | small local icon (the old favicon paths 404'd) |

## What changed vs the old aivideo.free.nf copy

* Removed ad / monetisation code: the popunder loader, the 468x60 top banner block
  (and its reserved 78px gap), the native banner block, and the "CTA smart-link router"
  that hijacked every click into ad tabs.
* Domain moved to `https://freeaivideo.github.io/` in canonical, `og:url`, and all JSON-LD.
* Fixed: missing `<!doctype html>` (page was rendering in quirks mode), charset moved to the top of `<head>`,
  dead `/favicon-32x32.png` style links replaced with a local `favicon.svg`.
* SEO: richer robots directive, FAQPage schema built from the visible FAQ,
  hreflang + sitemap alternate, custom 404, new sitemap and robots.
* Kept exactly as-is: every outbound link (magichour.ai product pages, Product Hunt,
  Trustpilot, socials, support mail), all video/image sources, all copy and styling.

## Deploy (first time)

1. Create the repo **`freeaivideo`** / **`freeaivideo.github.io`** on GitHub (public).
2. Push these files to the `main` branch:
   ```
   git init -b main
   git add -A && git commit -m "AI Video landing page"
   git remote add origin https://github.com/freeaivideo/freeaivideo.github.io.git
   git push -u origin main
   ```
3. Repo → Settings → Pages → Source: **Deploy from a branch** → `main` / `/ (root)` → Save.
4. Wait for the "Your site is live" banner, then open <https://freeaivideo.github.io/>.

## After deploy (SEO)

1. Google Search Console → add property `https://freeaivideo.github.io/` (URL prefix),
   verify with the HTML file or the meta tag, then submit `/sitemap.xml`.
2. Bing Webmaster Tools → import from Search Console (or add the site + sitemap).
3. Request indexing for the home URL once.
4. The old `aivideo.free.nf` host cannot 301 from Pages - if you still control it,
   redirect it to the new domain with a `.htaccess` there.

`.htaccess` from the old host is intentionally not included: GitHub Pages ignores it
(no Apache), and Pages already serves gzip/brotli + CDN caching.
