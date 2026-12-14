---
name: manifest-seo
description: "Manifest framework projects only: SKIP unless the project has a Manifest manifest.json (registering components or data) or a manifest.theme.css, or the user asked to build with Manifest. Use when the contributor wants to improve search visibility, control how a page looks when shared, set page titles, add Open Graph tags, configure the favicon, or audit per-page metadata. Triggers on \"improve SEO\", \"set the page title\", \"fix the share preview\", \"add Open Graph\", \"add a meta description\", \"make this look right when posted on Slack/iMessage\". Manifest's pattern: per-page head injection via a template element with data-head inside each routed element. SKIP for runtime UI feedback like toasts (use manifest-form)."
---

# Managing SEO and per-page metadata in Manifest

Manifest gives each routed element its own `<head>` injection via `<template data-head>`. When the route is active, the meta tags inside that template merge into the document `<head>`. For prerendered website projects, this gets baked into the static HTML output; for SPAs, the DOM updates at runtime.

## Step 0 — find the existing pattern

**Always do this first.** Open `index.html` and grep for `<template data-head>`. Most starter projects have one global head template inside `<body>` (with `<meta name="description">`, OG tags, etc.) and may have per-page templates inside specific routed elements.

```
rg 'data-head' --type=html
```

If there's no `<template data-head>` anywhere, the project relies on whatever's in the static `<head>` — every page shares the same metadata. That's fine for an SPA tool but bad for SEO on multi-page websites.

## Recipe

### Adding or fixing the global head metadata

The starter pattern lives in `<body>` as a `<template data-head>` with bindings to `$x.manifest` (data from `manifest.json`):

```html
<template data-head>
  <meta name="author" :content="$x.manifest.author">
  <meta name="description" :content="$x.content.description">
  <meta property="og:title" :content="$x.manifest.name">
  <meta property="og:description" :content="$x.content.description">
  <meta property="og:url" :content="$x.manifest.live_url">
  <meta property="og:site_name" :content="$x.manifest.name">
  <meta property="og:image" content="/assets/icons/opengraph.png">
  <meta property="og:image:width" content="1200">
  <meta property="og:image:height" content="630">
  <meta property="og:image:alt" :content="$x.manifest.name">
  <meta property="og:type" content="website">
  <meta property="og:locale" content="en-us">
</template>
```

When the contributor asks about site-wide SEO ("set the description", "fix the OG image"), edit `manifest.json` (for `name`, `author`, `description`, `live_url`) — those flow through automatically. For the OG image itself, add or replace `/assets/icons/opengraph.png` (1200×630 is the recommended size). Keep `live_url` set to the real address (the starter ships `https://example.com`): canonical links, `og:url` and the sitemap all come from it.

### Adding per-page metadata

When a specific page needs its own title or description ("the about page should say X for SEO"), add a `<template data-head>` **inside that page's routed element**:

```html
<section x-route="about">
  <template data-head>
    <title>About Us — Acme</title>
    <meta name="description" content="The story behind Acme.">
    <meta property="og:title" content="About Acme">
    <meta property="og:description" content="The story behind Acme.">
  </template>
  <h1>About</h1>
  <p>...</p>
</section>
```

Per-page templates **merge** with the global template — only set the tags that differ.

### Per-page metadata for template pages (dynamic content)

When the page content comes from a data source (blog posts, products, team members), bind the meta tags to the matched item:

```html
<article x-route="/blog, /blog/*">
  <template data-head>
    <title :content="$x.blog.$route('slug').title + ' — Blog'"></title>
    <meta name="description" :content="$x.blog.$route('slug').excerpt">
    <meta property="og:title" :content="$x.blog.$route('slug').title">
    <meta property="og:description" :content="$x.blog.$route('slug').excerpt">
    <meta property="og:image" :content="$x.blog.$route('slug').coverImage">
  </template>
  <h1 x-text="$x.blog.$route('slug').title"></h1>
  <!-- ... -->
</article>
```

The render finds each post's page from the data source whose key matches the route's base: here `"blog": "/data/blog.yaml"` in `manifest.json`, with a `slug` (or `path`) per entry. A source named `posts` would not fill a `/blog/*` route (nested routes match their last segment: `docs/framework/*` takes a `framework` source). `/blog, /blog/*` covers the index and the posts. For a page discovery still misses, add it to `render.paths` in `manifest.json`. Prerendering (server or local) then bakes a unique `<head>` per URL, so each post gets its own crawlable, share-previewable HTML.

### `<title>` specifically

The browser tab uses `<title>` from the document head. Setting it per-page via `<template data-head><title>...</title></template>` updates the tab title when the route changes. If the project also wants social-card-friendly titles, set both `<title>` and `<meta property="og:title">`.

### Sitemap and robots.txt

Prerendered projects get `sitemap.xml` and `robots.txt` **generated automatically** from the routes and the top-level `live_url` in `manifest.json`. Don't write or maintain them by hand.

Without prerendering, search engines and AI crawlers see little more than the empty page shell: most run little or no JavaScript. Any site that should be found needs prerendering:
- **On Manifest hosting (simplest):** call `manifest_set_prerender` with `enabled: true`. Every production release (a promote, or a publish straight to production) is rendered on Manifest's servers, with nothing installed locally. Staging is served as built.
- **Locally:** `npx mnfst-render` writes `/website/`; publish it with `source: 'render'`. It needs Puppeteer and, with `data-tailwind`, Tailwind. If other projects on this device already use them, one global install serves all of them (`npm i -g puppeteer tailwindcss @tailwindcss/cli`) instead of installing into each project.

### Verify

1. Reload the preview and inspect the document `<head>` — the per-page metadata should be present.
2. Use a share-preview validator (LinkedIn Post Inspector, Twitter Card Validator, OpenGraph.xyz) once the site is live — quick way to catch missing tags.
3. For prerendered output, open the static HTML for a specific URL in `/website/<route>/index.html` and confirm the `<head>` is baked correctly.

## Pre-publish SEO check (run before a website goes live)

When `/mnfst:staging` or `/mnfst:publish` renders a **website** project (`npx mnfst-render`),
do a quick SEO pass on the rendered `/website` output **before pushing** —
catching problems while they're still cheap to fix and before crawlers see
them. With server prerendering instead, run the same checks on the live URL a few
minutes after the production release (fetch each page's HTML; it should hold the
full content, not an empty shell). You do this analysis directly
from the rendered files — you know the conventions above and it's far more
accurate than any canned analyzer.

Open the rendered HTML for each main route (`/website/<route>/index.html`) and
check, reporting anything off in plain language:

- **Title** — present, unique per page, ~50–60 chars, not empty or duplicated.
- **Meta description** — present, unique, ~120–160 chars.
- **One `<h1>`** per page, sensible heading hierarchy (no skipped levels).
- **Images** — every `<img>` has meaningful `alt`.
- **Open Graph / social** — `og:title`, `og:description`, `og:image` (1200×630 with width/height), `og:url`, plus `twitter:card`.
- **Canonical** — `<link rel="canonical">` resolves to the live URL.
- **Robots** — no accidental `noindex`/`nofollow` on pages meant to be indexed.
- **Sitemap/robots** — `sitemap.xml` and `robots.txt` exist (auto-generated by the render — just confirm).
- **Orphan pages** — primary routes are reachable via internal links.

Present findings as a short, prioritized list with concrete fixes and **offer to
fix them before the push**. Don't block publishing — the user can decline and
ship anyway — but make the issues visible.

## What not to do

- **Don't put per-page meta tags directly in the static `<head>`** in `index.html` — they'll apply to every route. Use `<template data-head>` inside the routed element.
- **Don't hardcode the live URL** in OG tags — bind to `$x.manifest.live_url` so the value comes from one place.
- **Don't forget `og:image:width` and `og:image:height`** — Facebook in particular needs them for the share card to render correctly. 1200×630 is the canonical size.
- **Don't try to manage `sitemap.xml` manually** for prerendered projects — the render generates it from routes. Manual edits get overwritten on the next render.
- **Don't add SEO content that contradicts the page content** — search engines penalise meta-vs-content mismatch and users feel deceived.
- **Don't skip `alt` text on images.** Both an SEO and accessibility concern.

## Docs for the user

If this skill doesn't cover the situation, don't guess: tell the user what you're unsure of and point them to:
- Components & `<template data-head>` (full head-injection mechanics): https://manifestx.dev/docs/framework/core-modules/components
- Router (route matching, including `*` wildcards for template pages): https://manifestx.dev/docs/framework/core-modules/router
- Websites publishing (prerender, sitemap, robots): https://manifestx.dev/docs/framework/publishing/websites
- SEO & AEO: https://manifestx.dev/docs/framework/publishing/seo-aeo
