# Lawn & Leaf — Static Lawn Care Blog

A modern, lightweight, **zero-JavaScript** static blog built for **Cloudflare**
(deployed automatically from this GitHub repository).

## What's inside

- `index.html` — homepage (hero, featured guide, latest posts, topics, seasonal checklist)
- `posts/<slug>/index.html` — one folder per post (clean URLs like `/posts/how-to-mow-your-lawn/`)
- `about/index.html`, `404.html`
- `assets/css/style.css` — the only stylesheet (system fonts, automatic dark mode)
- `assets/images/` — compressed WebP images + JPG Open Graph images
- `sitemap.xml`, `robots.txt`, `feed.xml` (RSS), `site.webmanifest`
- `_headers` — Cloudflare cache + security headers

Every page includes SEO meta tags: title, description, canonical URL, Open Graph,
Twitter Card, and JSON-LD structured data (BlogPosting, BreadcrumbList, FAQPage).
The only `<script>` tags are JSON-LD data blocks — there is no executable JavaScript.

## Cloudflare deployment settings

- **Framework preset:** None
- **Build command:** *(leave empty)*
- **Build output directory:** `/` (repository root)
- **Production branch:** `main`

Pushing to `main` triggers a new deployment automatically.

## Domain

Canonical URLs, Open Graph tags, the sitemap and RSS feed use
**`https://myfirstblog.a-rizvee006.workers.dev`**.

If you add a custom domain later, do a find-and-replace of
`myfirstblog.a-rizvee006.workers.dev` with your new domain across all files, then push.

## Adding a new post

1. Copy an existing folder in `posts/` and rename it to your new slug
   (e.g. `posts/best-lawn-fertilizer/`).
2. Edit the `<title>`, meta description, canonical/OG URLs, JSON-LD, headings and content.
3. Add a card for the post on `index.html`.
4. Add the URL to `sitemap.xml` and an item to `feed.xml`.
5. Commit and push — Cloudflare deploys it automatically.

## Images

Photos are from [Pexels](https://www.pexels.com) (free to use), resized and
compressed to WebP for fast loading.
