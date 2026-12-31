---
name: frase-headless-frontend
description: "Build a headless Next.js front end on FraseCMS that matches the hosted blog: posts, category, tag and author pages, JSON-LD, sitemap, RSS, llms.txt, Markdown copies, forms, theme, draft preview, redirects and instant revalidation. One command scaffolds it; every step names the SDK call and the MCP or CLI command."
---

# Build a Headless Front End on FraseCMS

This skill teaches you how to put a FraseCMS site on the customer's own Next.js App Router front end so it serves what the hosted blog serves, then keep it fresh. Read it end to end once; each step names the package export to call and the MCP or CLI command where one exists.

**Works with:** the hosted Frase MCP endpoint (`https://next.frase.io/api/mcp`) or the Frase CLI, plus the published npm packages `@frase/headless-adapter` and `@frase/delivery`.

## What you are building

| Page or file | Address (the URL map's defaults) | What serves it |
|---|---|---|
| Blog index | `/blog` | `listPosts` with `PostList` in `app/blog/page.tsx` |
| Post | `/blog/{slug}` | `getPost`, `blogPostMetadata`, `FraseBody` in `app/blog/[slug]/page.tsx` |
| Category archive | `/blog/category/{slug}` | `listCategories`, `listPosts` in `app/blog/category/[slug]/page.tsx` |
| Tag archive | `/blog/tag/{slug}` | `listTags`, `listPosts` in `app/blog/tag/[slug]/page.tsx` |
| Author page | `/blog/author/{slug}` | `getAuthor`, `listPosts` in `app/blog/author/[slug]/page.tsx` |
| Theme | every blog page | `getTheme`, `themeCss` in `app/blog/layout.tsx` |
| Sitemap | `/sitemap.xml` | `siteSitemap` in `app/sitemap.ts` |
| RSS feed | `/blog/feed.xml` | `createBlogFeedRoute` in `app/blog/feed.xml/route.ts` |
| llms.txt, llms-full.txt | `/llms.txt`, `/llms-full.txt` | `createLlmsTxtRoute`, `createLlmsFullTxtRoute` |
| Markdown copy of a post | `/blog/{slug}.md` | `createMarkdownRoute` in `app/api/frase/markdown/[slug]/route.ts` |
| Draft preview | `/api/frase-preview` | `createBlogPreviewRoute`, then `readBlogPreviewPost` on the post page |
| Revalidation webhook | `/api/frase/revalidate` | `createBlogRevalidateRoute` in `app/api/frase/revalidate/route.ts` |
| Redirects and Markdown for agents | every request | `createStudioRedirectMiddleware`, `createStudioMarkdownMiddleware` in `proxy.ts` |

## Step 1: Confirm the site

1. MCP: `list_sites`, then `cms_site` with `action: "headless_urls"` to read the site's URL patterns. CLI: `frase sites list`, then `frase cms headless-urls --site <site-id>`.
2. The site must be headless with its own domain saved in Frase. On a site that is headless already, MCP `cms_site` with `action: "set_headless"` or `frase sites headless-site <site-id> --domain www.example.com` saves the domain, and `--extra-websites` the other addresses its forms may be sent from. If the customer wants other addresses than the defaults above, set them now: MCP `cms_site` with `action: "set_headless_urls"`, or CLI `frase cms headless-urls --site <site-id> --post "/articles/{slug}" --yes`. Every address Frase sends (`url` on posts, authors, categories and tags) follows the patterns, and the starter's links use them.

## Step 2: Scaffold

In the customer's Next.js project root, run:

```
npm install @frase/headless-adapter @frase/delivery
npx @frase/headless-adapter init --blog --site-url <site-address>
```

`init` signs in through the browser (no secret to copy), takes the site's own address from `--site-url` (replace `<site-address>` with the customer's own domain, with https://), writes the delivery token to `.env.local`, and writes the routes in the table. It never overwrites a file that exists: it prints each one it skipped, with the lines to merge by hand where a clash needs them. Without `--blog` it writes everything but the blog pages. Without `--site-url` it asks for the address in a terminal; with no one to answer, it stops with exit code 1 and names the flag.

No terminal? Ask the Frase Agent in the app to set up a headless blog with the blog pages: it hands out the same blog pages plus the Markdown, llms.txt, feed and preview routes. It does not hand out the revalidation route or the sitemap, so the pages refresh within an hour; running `init --blog` later adds both and keeps every file already there.

## Step 3: Read the code you now own

- `lib/frase.ts` holds `fraseConfig` (site, delivery token from the environment, API address, the site's own address).
- `lib/frase-blog.tsx` builds a `FraseDeliveryClient` whose reads Next.js caches under Frase's tags (`frase:post`, `frase:category:{slug}`, `frase:tag:{slug}`, `frase:author:{slug}`, `frase:theme`), the tags the revalidation route clears.
- The post page writes each JSON-LD document `blogPostMetadata` returns, with `<` escaped, and passes its `metadata` (canonical and the Markdown copy's alternate) to Next.js.
- `FraseBody` renders the post's body with its forms, calls to action and embeds in place. Override a part with `components` (for example `components={{ form: MyForm }}`) and keep the defaults for the rest.

Style freely: the theme's CSS variables (`--cms-*`) are on every blog page.

## Step 4: Preview and webhooks

1. **Preview:** save `https://<site>/api/frase-preview?slug={slug}&token={token}` as the site's Preview link (MCP `cms_site` with `action: "set_headless_urls"` and its `preview` pattern, or CLI `frase cms headless-urls --site <site-id> --preview "https://<site>/api/frase-preview?slug={slug}&token={token}" --yes`). The post page shows the draft only in Draft Mode.
2. **Webhooks:** create one webhook at `https://<site>/api/frase/revalidate` for `cms.post.created`, `cms.post.published`, `cms.post.updated`, `cms.post.deleted`, `cms.taxonomy.updated`, `cms.redirect.updated` and `cms.theme.updated`. MCP: `write_webhook`. CLI: `frase webhook create --name "Revalidate" --url https://<site>/api/frase/revalidate --events cms.post.created,cms.post.published,cms.post.updated,cms.post.deleted,cms.taxonomy.updated,cms.redirect.updated,cms.theme.updated`. Put its signing secret in the variable `init`'s closing message names. A request without a valid signature for this site changes nothing.

## Step 5: Verify

1. Deploy, then open a post, a category, a tag and an author page, `/sitemap.xml`, `/blog/feed.xml`, `/llms.txt` and one post's `.md` address.
2. Ask the Frase Agent in the app to check the headless site: `verify_headless_adapter_surfaces` probes llms.txt, llms-full.txt and a post's Markdown copy on the site's own domain, and reports each as found, missing or unknown, never a guess.
3. Publish a small edit and confirm the page changes within seconds (the webhook), not within the hour (the cache).

## Known differences from the hosted blog

The starter matches the hosted blog's pages, structured data and discovery files. A CI guard in Frase fails when the hosted blog gains a step the starter lacks, so this list stays current. Today the differences are:

- The hosted sitemap also lists the blog index and the category, tag and author archives; `siteSitemap` lists posts and Agentic CMS pages. Add archive entries to `app/sitemap.ts` yourself if you want them now.
- The hosted post's JSON-LD names its category trail and tags (`articleSection`, `keywords`); the delivered JSON-LD does not yet.
- Header, footer, analytics, consent and custom code are the customer's own layout's, not Frase's.

## Rules

- Never print, log or commit the delivery token or the webhook secret. `.env.local` stays out of git.
- Never edit a file `init` skipped without reading it first: it is the customer's.
- Use only the public exports named here; the packages' internal files may change.
