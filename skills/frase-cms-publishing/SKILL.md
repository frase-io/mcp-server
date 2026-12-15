---
name: frase-cms-publishing
description: "Publish and manage content on FraseCMS, WordPress, Webflow, Sanity and Wix with Frase: publishing rules, scheduling, CMS posts, imports, redirects and auto-optimization. Works via MCP or CLI."
---

# FraseCMS and CMS Publishing

This skill teaches you how to publish content to a connected CMS with Frase, manage FraseCMS posts, import content, and use auto-optimization (the watchdog).

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`)

## Prerequisites

- Frase MCP server connected OR `frase` CLI installed (`npx @frase/cli`)
- `FRASE_API_KEY` environment variable set (get from https://next.frase.io/settings/api-keys), or run `frase login` once
- A Frase site with at least one CMS connection (check: `list_cms_connections` / `frase cms connections`)

## Supported CMS Platforms

`publish_content` takes `destination`: `frase_cms`, `wordpress`, `webflow`, `sanity` or `wix`.

| Platform | Drafts | Scheduling |
|----------|--------|-----------|
| FraseCMS (`frase_cms`) | Yes | Yes |
| WordPress | Yes | Yes |
| Webflow | Yes | No |
| Sanity | Yes | No |
| Wix | Yes | No |

A scheduled publish to Webflow, Sanity or Wix is refused. FraseCMS is built in; the others connect to your own site. Connections for WordPress, Webflow, Sanity and Wix, and FraseCMS hosting (domain setup), are set up in the Frase web app, not from the CLI or MCP.

## Workflow

### Step 1: Check CMS Connections

**Via MCP:**
```
1. Use `list_cms_connections` with site_id
2. Review connected platforms and their status
3. If none exist, connect one in the Frase web app
```

**Via CLI:**
```bash
frase cms connections --site-id <id>
frase cms setup --site-id <id> --provider frase   # enables FraseCMS for the site
```

### Step 2: Publish Content

Check the article's scores and rules first (see the checklist below).

**Via MCP:**
```
1. Use `publish_content` with:
   - content_id: the content to publish (required)
   - destination: frase_cms, wordpress, webflow, sanity or wix
   - site_id: your site ID
   - status: "publish" (default) or "draft"
   - scheduled_at: UTC datetime ending in Z, like 2026-12-01T10:00:00Z (offsets are refused;
     FraseCMS and WordPress only; cannot be combined with status "draft")
   - preview: true is a dry run: it shows what would happen, so show the person and publish on their yes
   - unschedule: true clears a scheduled publish (needs only content_id)
2. Confirm the published URL in the response
```

**Via CLI:**
```bash
frase publish <content-id> --site-id <id> --cms frase_cms --preview
frase publish <content-id> --site-id <id> --cms frase_cms
frase publish <content-id> --site-id <id> --cms wordpress
frase publish <content-id> --site-id <id> --cms frase_cms --schedule "2026-12-01T09:00:00Z"
frase publish <content-id> --unschedule
```

### Step 3: Work With CMS Posts Directly

For posts in FraseCMS. These tools read and write FraseCMS posts only; they do not list or change posts in a connected WordPress, Webflow, Sanity or Wix account (publish there with `publish_content`):

**Via MCP:**
```
1. `list_cms_posts` with site_id: filter by status (draft, published, scheduled), type, category, tag, author,
   updated_since; `q` does ranked full-text search; sort `demand` puts the posts visitors ask about most first
2. `cms_post` with action `get` (post_id), `get_by_slug` (site_id, slug) or `performance` (Search Console metrics,
   quality scores, health, visitor demand)
3. `write_cms_post` with action `create` (site_id, title, content as HTML) or `update` (post_id).
   Omitted fields stay; an empty list clears. Pass expected_updated_at on update to avoid overwriting a newer edit
4. `bulk_cms_posts` with action `publish`, `unpublish` or `delete` and post_ids (1 to 25).
   Each id succeeds or fails on its own; delete needs delete scope
```

**Via CLI:**
```bash
frase cms posts --site-id <id> --status draft --page-size 50
frase cms posts:get --id <post-id>
frase cms posts:publish --id <post-id>
frase cms posts:bulk-publish --ids <id1>,<id2>
```

### Step 4: Bring In Existing Content

- `import_content`: bring ONE article into Frase to edit and optimize. Importing from your connected CMS is free: send the post's address as `source_url` (or its `cms_post_id`); `from_cms: true` with `dry_run: true` lists the CMS posts not in Frase yet and imports nothing. The first time Frase AI writes on such an article it uses 1 article, once. A URL not in your CMS, or pasted `body` (with `title`), uses 1 article. An article already in Frase (same title, address or CMS post) is not imported again and uses none: the existing document comes back, and you revise it with `update_content`, then `rescore_content`. Set `target_keywords` or the SEO score is capped. To only score a live URL use `audit_page`. CLI: `frase content import --url <address>`, `--cms-post-id <id>`, or `--from-cms --dry-run`.
- `import_cms_posts`: bulk copy posts you supply into FraseCMS hosting (not for bringing a connected CMS's posts into Frase as articles; that is `import_content`, free): `site_id` plus a `posts` array (up to 100, each with `title` and HTML `content`). It does not fetch posts from another CMS; you bring the export. It runs async and returns a job ID; poll `get_cms_import_status` (CLI: `frase cms import --site-id <id> --file <path>`, then `frase cms import:status --job-id <id>`).
- `rehost_cms_media`: copy an external https image to Frase storage so published content never hotlinks it.

### Step 5: Redirects and Site Settings

- `list_redirects` and `write_redirect` (action `create`, `update` or `delete`): list a site's redirects (`chains: true` lists multi-hop chains and loops to fix), and change them; the public site follows a change at once. Both are listed only on the hosted endpoint https://next.frase.io/api/mcp and still run by name on the npm server. CLI: `frase cms redirects:import`.
- `cms_site`: a FraseCMS site's settings. Actions `answers_chat` (read), `answers_chat_on`, `answers_chat_off`, `delivery_token` (shows the live credential, on request), `rotate_token` (replaces all issued tokens), `preview_link` and `preview_revoke` (private links to a new site), and `page_address` (Sanity URL pattern, needs `confirmed: true`).

### Step 6: Enable Auto-Optimization (Watchdog)

Frase's watchdog watches content for decay (age, traffic, rankings, competitors) and auto-applies safe suggestions.

Auto-apply covers these suggestion types: add section, expand section, update stats, add FAQ, improve meta, add internal links and update heading. Your workspace policy can withhold any of them.

**Via MCP:**
```
1. Use `get_auto_optimization_status` with site_id to check current status
2. Use `toggle_auto_optimization` with site_id and enabled: true or false
3. Frase takes a rollback snapshot before it applies an optimization suggestion to an article
```

Auto-optimization has no CLI command; use MCP or the Frase web app. For a single CMS post, `republish_content` (optimization_id, content_id, application_id) accepts an applied suggestion and updates the CMS post in place.

## Publishing Checklist

1. **Scores look good.** A good working target is 70 or more (the app's ladder: 80 Good, 60 Fair, 40 Needs work). That is advice, not a rule the platform enforces.
   ```bash
   frase optimize start --content-id <id>
   frase content get <content-id>
   ```

2. **Rules pass.** Enforced server-side: publishing or scheduling a post that fails an error-severity rule returns 422 `rules_blocked`. Warning-only refusals can be overridden with `force: true` (`--force` on the CLI); `retry_with_force: true` marks them. Preflight before writing:
   ```bash
   # a content item, a CMS post, or a local file; --set-id optional (= all enabled sets)
   frase rules evaluate --content-id <id>
   frase rules evaluate --post <post-id>
   frase rules evaluate --file draft.html --site-id <site-id>
   ```
   Note: regex rules match the text as stored, so a pattern written against markdown syntax (for example `^#` headings) will not match a CMS post's HTML.

3. **Meta tags set** (title, description)
4. **Internal links included**
5. **CMS connection active**
   ```bash
   frase cms connections --site-id <id>
   ```

## Key Principles

1. **Check before publishing**: scores, rules and a `preview` dry run
2. **Scheduling is limited**: only FraseCMS and WordPress can schedule, with a UTC time
3. **Enable auto-optimization**: let the watchdog catch content decay early
4. **One source of truth**: manage publishing through Frase for consistent tracking
5. **Monitor after publishing**: set up AI visibility tracking for published content
