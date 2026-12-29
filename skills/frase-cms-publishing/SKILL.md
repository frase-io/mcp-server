---
name: frase-cms-publishing
description: "Publish and manage content on FraseCMS, WordPress, Webflow, Sanity, and Wix with Frase: surface routing, rule evaluation, two-step bulk approval, draft-first CMS posts, media rehosting, imports, redirects, scheduling, and auto-optimization. Works via MCP or CLI."
---

# FraseCMS and Multi-CMS Publishing

This skill teaches you how to route content to the right publishing surface, enforce Frase's rule and approval safety gates, structure posts for AEO/GEO machine readability, and manage redirects, imports, and auto-optimization.

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`).

## Tool Availability

- **Default (`basics` + `grow`, listed out of the box):** `list_sites`, `list_cms_connections`, `evaluate_rules`, `publish_content`, `list_cms_posts`, `cms_post`, `write_cms_post`, `bulk_cms_posts`, `rehost_cms_media`, `import_content`, `get_job_status`, `get_content`, `update_content`, `rescore_content`, `studio_page` (hosted), `studio_publish` (hosted).
- **Requires `?toolsets=site_setup` (or `FRASE_MCP_TOOLSETS=basics,grow,site_setup`):** `cms_site`, `import_cms_posts`, `get_cms_import_status`, plus hosted-only `list_redirects`, `write_redirect`, `cms_taxonomy`.
- **Requires `?toolsets=improve` (or `FRASE_MCP_TOOLSETS=basics,grow,improve`):** `get_auto_optimization_status`, `toggle_auto_optimization`, `republish_content`, `start_optimization`, `get_optimization`, `resolve_optimization`.
- **Requires `?toolsets=audits`:** `audit_page` (for scoring an external live URL without importing it).
- **Fallback rule:** If a tool is not listed in your session, tell the user which `?toolsets=` group to enable (for example `https://next.frase.io/api/mcp?toolsets=grow,site_setup,improve` or `FRASE_MCP_TOOLSETS=basics,grow,site_setup,improve`), or use the default-listed core publishing tools (`evaluate_rules`, `publish_content`, `write_cms_post`, `bulk_cms_posts`, `rehost_cms_media`) rather than guessing or failing silently.

## Prerequisites

- Frase MCP server connected OR `frase` CLI installed (`npx @frase/cli`).
- For stdio/CLI: `FRASE_API_KEY` set (from https://next.frase.io/settings/api-keys) or signed in via `frase login`.
- At least one CMS connection verified via `list_cms_connections` (`frase cms connections`).

## Surface Routing Tree (Pick the Right Tool Path First)

Choose the exact path based on what you are publishing:

1. **Frase Content article (`content_id`) -> WordPress, Webflow, Sanity, Wix, or FraseCMS blog:**
   - Run `evaluate_rules` (`content_id`) -> `publish_content` (`preview: true`) -> show preview, scores, and warnings -> wait for explicit human "yes" -> `publish_content`.
2. **Direct FraseCMS blog post (`post_id`):**
   - Rehost any external images with `rehost_cms_media` -> create or edit with `write_cms_post` (always default `status: "draft"` on `create`) -> populate `faqs`, `authors`, and `related_post_ids` -> run `evaluate_rules` -> publish with `bulk_cms_posts` (`action: "publish"`) using the two-step `review_required` -> `approval_codes` handshake below.
3. **Designed marketing, pricing, comparison, or interactive landing page on FraseCMS:**
   - Use `studio_page` + `studio_publish` (see `frase-studio`). Never push designed pages through `write_cms_post`.

## Supported CMS Platforms (`publish_content`)

`publish_content` accepts `destination`: `frase_cms`, `wordpress`, `webflow`, `sanity`, or `wix`.

| Platform | Drafts | Scheduling |
|----------|--------|-----------|
| FraseCMS (`frase_cms`) | Yes | Yes |
| WordPress | Yes | Yes |
| Webflow | Yes | No |
| Sanity | Yes | No |
| Wix | Yes | No |

Scheduled publishes to Webflow, Sanity, or Wix are refused. Connections for WordPress, Webflow, Sanity, and Wix, plus FraseCMS domain setup, are configured in the Frase web app.

## Workflow

### Step 1: Check Connections and Pre-Flight Rules (Mandatory)

**Via MCP:**
```
1. Call `list_cms_connections` with `site_id` to confirm the target destination is active.
2. Call `evaluate_rules` (default `grow` toolset) with `content_id` (or draft text + `site_id`) BEFORE proposing publish.
   - Error-severity failures block publishing (`422 rules_blocked`). Fix them before asking the user to publish.
   - Warning-severity findings must be shown clearly to the user.
   - Note: regex rules evaluate stored text as-is, so a pattern targeting Markdown syntax (like `^#`) will not match stored CMS post HTML.
```

**Via CLI:**
```bash
frase cms connections --site-id <id>
frase rules evaluate --content-id <id>
frase rules evaluate --post <post-id>
frase rules evaluate --file draft.html --site-id <site-id>
```

### Step 2: Publish a Frase Article (`publish_content`)

**Ironclad safety gate:** Never call `publish_content` live without first running `evaluate_rules`, running `publish_content` with `preview: true`, showing scores/warnings/preview to the user, and getting explicit human confirmation.

**Via MCP:**
```
1. Dry run first: call `publish_content` with `content_id`, `destination`, `site_id`, `status` ("publish" or "draft"), optional `scheduled_at`, and `preview: true`.
2. Show the user the dry-run preview, SEO/GEO scores, target URL/destination, and any rule warnings.
3. Wait for explicit human "yes" in the conversation.
4. Call `publish_content` without `preview: true`.
   - `scheduled_at` must be UTC ending in `Z` (for example `2026-12-01T10:00:00Z`), FraseCMS or WordPress only, and cannot be combined with `status: "draft"`.
   - `unschedule: true` clears a scheduled publish (takes only `content_id`).
   - **Ban silent `force: true`:** Never pass `force: true` unless you showed every exact warning-level rule violation and the user explicitly approved overriding them.
5. Confirm the live URL in the response.
```

**Via CLI:**
```bash
frase publish <content-id> --site-id <id> --cms frase_cms --preview
frase publish <content-id> --site-id <id> --cms frase_cms
frase publish <content-id> --site-id <id> --cms frase_cms --schedule "2026-12-01T09:00:00Z"
frase publish <content-id> --unschedule
```

### Step 3: Create, Structure, and Publish FraseCMS Posts Directly

These tools operate on FraseCMS posts only (not WordPress, Webflow, Sanity, or Wix).

**Machine-readable AEO/GEO & media rules before publishing:**
- **Always rehost external images first:** Call `rehost_cms_media` on every external `https://` image URL so published posts never break from hotlink removal.
- **Always populate structured fields on `write_cms_post`:**
  - `faqs`: structured Q&A pairs (FraseCMS automatically emits `FAQPage` JSON-LD for Google and AI engines).
  - `authors`: verified author attribution for E-E-A-T.
  - `related_post_ids`: real live sibling posts to reinforce topic-cluster internal links.
  - Meta title (`<= 60` chars) and meta description (`<= 155` chars).
- **Default to draft on create:** Always pass `status: "draft"` on `write_cms_post` (`action: "create"`). **`status` is `create`-only**; publishing or unpublishing an existing post must go through `bulk_cms_posts`.
- **Prevent edit collisions:** Pass `expected_updated_at` on `write_cms_post` (`action: "update"`). Omitted fields stay untouched; an empty list clears a field.

**Via MCP:**
```
1. `list_cms_posts` with `site_id`: filter by `status` (draft, published, scheduled), `type`, `category`, `tag`, `author`, `updated_since`, or `q` (ranked full-text search); sort `demand` surfaces posts visitors ask about most.
2. `cms_post` with `action: "get"` (`post_id`), `"get_by_slug"` (`site_id`, `slug`), or `"performance"` (GSC metrics, quality scores, health, visitor demand).
3. `rehost_cms_media` for all external image URLs.
4. `write_cms_post` with `action: "create"` (`site_id`, `title`, HTML `content`, `status: "draft"`, `faqs`, `authors`, `related_post_ids`) or `action: "update"` (`post_id`, `expected_updated_at`).
5. Run `evaluate_rules` before proposing publish.
6. Publish via the two-step `bulk_cms_posts` handshake below.
```

#### Pre-Consent + Two-Step `bulk_cms_posts` (`action: "publish"`) Handshake

**Important:** `bulk_cms_posts` with `action: "publish"` is **not** a dry-run preview. Any post in `post_ids` that is not held by the site's review policy goes live **immediately** on the first call, even if other posts in the same batch return `review_required`.

1. **Before the first `bulk_cms_posts` (`action: "publish"`) call:** Inspect each target post with `cms_post` (`action: "get"` or `"preview"`) and run `evaluate_rules`. Show the user the draft preview link, title, planned URL, and all rule warnings, and get an explicit **"yes"** in the conversation before calling `bulk_cms_posts` (`action: "publish"`).
2. Only after explicit human consent, call `bulk_cms_posts` with `action: "publish"` and `post_ids` (1 to 25). Unheld posts publish immediately; held posts publish nothing and return `review_required` with title, draft preview link, planned URL, rule warnings (plus full text if the link omits any part), and a version-locked, 30-minute expiring `approval_codes` token.
3. For any held posts returned with `review_required`, show the user the exact held-post details and rule warnings, confirm their explicit **"yes"** for those posts, and re-call `bulk_cms_posts` with `action: "publish"`, `post_ids`, and `approval_codes`.
   - If a held post changed since its code was issued, the server refuses and returns a new diff + code to show the user.
   - `force: true` **never** approves a `review_required` post, and must never be passed silently.
   - With an API key or a workspace policy requiring in-app approval, direct the user to approve in Frase.
4. `bulk_cms_posts` also supports `action: "unpublish"` and `action: "delete"` (requires delete scope and explicit human confirmation).

**Via CLI:**
```bash
frase cms posts --site-id <id> --status draft --page-size 50
frase cms posts:get --id <post-id>
frase cms posts:publish --id <post-id>
frase cms posts:bulk-publish --ids <id1>,<id2>
```

### Step 4: Import Existing Content

- **Bring connected CMS posts into Frase to edit/optimize (`import_content`, default `grow`):** Free for posts already in your connected CMS (`source_url`, `cms_post_id`, or `from_cms: true` with `site_id` + `dry_run: true` first to preview groups and optional `cluster` routing via `default` or `path_prefix`; poll `get_job_status` with `type: "import"`). Set `target_keywords` so the SEO score is not capped. Duplicates return the existing Frase document without consuming an article.
- **Bulk-upload external HTML exports into FraseCMS hosting (`import_cms_posts`, `?toolsets=site_setup`):** Accepts `site_id` and up to 100 `posts` (`title` + HTML `content`). Poll `get_cms_import_status` for completion.

### Step 5: Redirects and FraseCMS Site Settings (`?toolsets=site_setup`)

- `list_redirects` (hosted): list redirects (`from`, `to`, `status`, `active`), or pass `chains: true` to catch multi-hop chains and loops.
- `write_redirect` (hosted): `action` `create`, `update`, or `delete`. **Takes effect on the live site immediately**, so always confirm with the user before writing or deleting a redirect.
- `cms_site`: manage `answers_chat` / `answers_chat_on` / `answers_chat_off`, `delivery_token` (only when explicitly requested), `rotate_token` (replaces all issued tokens; confirm first), `preview_link` / `preview_revoke`, and `page_address` (Sanity URL pattern, requires `confirmed: true`).
- `cms_taxonomy` (hosted): manage categories, tags, and authors.

### Step 6: Watching, Automatic Fixes & Republish (`?toolsets=improve`)

```
1. Call `get_auto_optimization_status` with `site_id`.
2. To catch content decay, turn on watching for the page with `toggle_content_monitoring`. Automatic fixes (Scale and up) is a separate step that puts fixes into the article in Frase; the live page changes only after a person publishes. Before turning it on with `toggle_auto_optimization` (`site_id`, `enabled: true|false`), tell the person which kinds of fix, how many automatic fixes are left and when the count resets (`automatic_fixes` in `get_auto_optimization_status`), and get a yes. A lost AI citation produces suggestions for review. Adding suggestions from one of them to the article uses one automatic fix.
   - Safe auto-apply covers: add section, expand section, update stats, add FAQ, improve meta, add internal links, and update heading (workspace policy can withhold any type).
   - Frase creates a rollback snapshot before applying any suggestion.
3. For a single optimized post, use `republish_content` (`optimization_id`, `content_id`, `application_id`) after confirming the applied edit.
```

## Mandatory 6-Point Pre-Review Self-Audit Gate

Before proposing any live publish, verify:
1. Opening 3 lines earn buyer attention with zero generic fluff.
2. Clear ICP and non-leaky conversion path.
3. Every claim matches verified facts or user proof (zero fabricated stats).
4. Crisp meta title/description, 40 to 60 word direct answers, clean tables, `faqs` JSON-LD, `authors`, `related_post_ids`, and rehosted images.
5. Confirmed no competing live URL was cannibalized.
6. `evaluate_rules` ran cleanly and the preview link + warnings are ready to present.

## Compounding Loop Handoffs

- **Upstream:** Drafts from `frase-content-pipeline`, refreshes from `frase-content-optimization`, or pages from `frase-studio`.
- **Downstream:** Set up AI Visibility tracking (`frase-ai-visibility`) and turn on watching (`toggle_content_monitoring`) so every published asset compounds.
