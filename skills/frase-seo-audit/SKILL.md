---
name: frase-seo-audit
description: "Run and interpret SEO and GEO audits using Frase: Priority 0 crawl, index, and AI-access blockers first, site and single-page audits, recurring audits, cannibalization detection, internal links, and verified fix workflows. Works via MCP or CLI."
---

# Frase SEO & GEO Audit: Priority 0 Access Blockers to Verified Fixes

This skill teaches you how to run site and single-page audits in Frase, eliminate **Priority 0 crawl, index, and AI-bot access blockers** before touching copy, and convert audit findings into verified ranking and citation gains.

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`).

## Tool Availability

- **Requires `?toolsets=audits` (or `FRASE_MCP_TOOLSETS=basics,grow,audits`), NOT in default `basics,grow`:** `list_audits`, `start_audit`, `get_audit`, `export_audit`, `audit_page`, `get_site_health`, `get_cannibalization`, `get_link_graph`, plus hosted-only `audit_repeats` and `get_audit_resolution`.
- **Requires `?toolsets=improve` (for suggestion-based fixes):** `start_optimization`, `get_optimization`, `resolve_optimization`, `republish_content`.
- **Optional companions:** `?toolsets=ai_visibility` unlocks `get_crawler_logs` (essential for Priority 0 AI-bot access checks); `?toolsets=site_setup` unlocks hosted `list_redirects` (`chains: true`) and `write_redirect`.
- **Default (`basics` + `grow`, always listed):** `list_sites`, `get_usage`, `get_job_status`, `get_next_actions`, `briefing` (hosted), `traffic`, `content_revision` (hosted), `import_content`, `evaluate_rules`, `publish_content`.
- **Fallback rule:** Standard MCP clients validate calls against `tools/list`. If `start_audit` or `get_site_health` is not listed in your session, ask the user to connect with `?toolsets=audits,improve` (for example `https://next.frase.io/api/mcp?toolsets=grow,audits,improve,ai_visibility` or `FRASE_MCP_TOOLSETS=basics,grow,audits,improve,ai_visibility`) rather than guessing or failing silently. Until enabled, use `get_next_actions` and `briefing` (`action: "site"`) for existing audit highlights.

## Prerequisites

- Frase MCP server connected with `?toolsets=audits,improve` (and ideally `ai_visibility`) OR `frase` CLI installed (`npx @frase/cli`).
- For stdio/CLI: `FRASE_API_KEY` set (from https://next.frase.io/settings/api-keys) or signed in via `frase login`.
- Target `site_id` confirmed via `list_sites`.

## Workflow

### Step 1: Check Allowance and Run (or Inspect) a Site Audit

Site health, cannibalization, and link graph tools read from a completed audit. Check `list_audits` first so you do not burn audit page allowance unnecessarily if a recent audit already exists.

**Via MCP (`?toolsets=audits`):**
```
1. Call `list_audits` with `site_id` to see if a recent completed audit already exists.
2. Before starting a new crawl, call `get_usage` to check remaining audit page allowance and confirm scope (`type`, `max_pages` or `selected_page_urls`) with the user.
3. Call `start_audit` with `site_id` and `type`:
   - Valid `type` values: `"full"`, `"technical"`, `"content"`, `"quick"`, `"section"`
   - Uses audit pages up to `max_pages` (server default) or 1 per `selected_page_urls` entry.
4. Poll `get_job_status` until the audit completes.
5. Call `get_audit` with `include_pages: true` to inspect page-level scores and issues.
```

**Single-page audit (uses 1 audit page, imports nothing):**
- Call `audit_page` with `url` (optional `keyword`) for immediate SEO, GEO, and E-E-A-T scores and issues. To edit that URL inside Frase later, import it with `import_content`.

**Via CLI:**
```bash
frase audit start --site-id <id> --type full
frase job status <audit-id>
frase audit get <audit-id>
```

### Step 2: Check Site Health, Cannibalization, Links, and AI Bot Access

**Via MCP:**
```
1. `get_site_health` (`site_id`): overall health score (0 to 100), technical/content/GEO averages, and issue counts by severity.
2. `get_cannibalization` (`audit_id` from `list_audits` or `get_audit`): keyword groups where multiple pages split rankings and authority.
3. `get_link_graph` (`page_id` from `get_audit` with `include_pages: true`): inbound/outbound links, link depth, and authority per page (for the site-wide orphan summary, use CLI `frase health links --site-id <id>`).
4. `export_audit` (`format: "csv"` or `"json"`): full issue spreadsheet when auditing large sites.
5. If `?toolsets=ai_visibility` is enabled: call `get_crawler_logs` (`site_id`) to check whether GPTBot, OAI-SearchBot, PerplexityBot, and ClaudeBot are blocked or hitting 4xx/5xx errors.
6. If `?toolsets=site_setup` is enabled: call `list_redirects` (`site_id`, `chains: true`) to detect multi-hop redirect chains and loops.
7. Cross-reference with `traffic` (`gsc_pages`, `bing_overview`, `bing_pages`, `ga4_pages`, `ai_referrals`) so every fix is weighted by Google, Bing, AI referral, and conversion leverage (offer `traffic` `action: "connect_link"` with `provider: "bing"` if Bing Webmaster Tools is disconnected).
```

**Via CLI:**
```bash
frase health overview --site-id <id>
frase health issues --site-id <id>
frase health cannibalization --site-id <id>
frase health links --site-id <id>
frase audit export <audit-id> --format csv
```

### Step 3: Prioritize Fixes (Priority 0 Access Blockers FIRST)

**Never optimize content on a URL that Google or AI crawlers cannot index.** Always fix in this exact order:

0. **Priority 0: Crawl, Index & AI-Access Blockers (Fix Immediately):**
   - Accidental `noindex`, broken `robots.txt` rules, or blocked AI crawlers (GPTBot, OAI-SearchBot, PerplexityBot, ClaudeBot seen in `get_crawler_logs`; check Google-Extended in `robots.txt` only, because it never visits a site).
   - 5xx server errors, broken money pages (4xx), canonical loops or wrong canonicals pointing off-page, and multi-hop redirect chains (`list_redirects` `chains: true`).
   - Unreachable sitemap/rendering failures or sudden Bing Webmaster deindexing (`traffic` `action: "bing_overview"` / `"bing_pages"`) that leave key commercial pages invisible to Google, Bing, and ChatGPT/Copilot grounding.
1. **Priority 1: High-Revenue / High-Traffic Pages With Low SEO/GEO Scores or Declining Conversions:**
   - Commercial pages with strong impressions or GA4 sessions (`traffic` `gsc_pages` / `ga4_pages` / `ai_referrals`) scoring under 70 or leaking conversions.
2. **Priority 2: Keyword Cannibalization Conflicts:**
   - Consolidate competing pages (301 redirect via `write_redirect` after user confirmation, or differentiate intent sharply) so authority stops splitting.
3. **Priority 3: Striking-Distance Pages & Citation Drops:**
   - Queries at positions 8 to 20 (`gsc_queries`, `min_position: 8`, `max_position: 20`) and pages with lost AI citations (`list_performance_alerts` with `site_id`).
4. **Priority 4: Orphan Commercial Pages & Internal Link Equity:**
   - Add contextual internal links from high-authority hubs to orphan or deep commercial pages (`get_link_graph`).
5. **Priority 5: Secondary Technical Hygiene & Thin Content:**
   - Missing meta tags, image alt text, broken outbound links, and consolidating or upgrading thin pages.

### Step 4: Execute Fixes Safely & Verify

**Via MCP:**
```
1. For Frase articles (`content_id`): revise via `content_revision` (default hosted `grow`) or `start_optimization` -> `get_optimization` -> `resolve_optimization` (`action: "apply"`, `?toolsets=improve`). Cap at 2 passes.
2. For drafted fixes on an audited page: inspect `get_audit_resolution` (hosted `?toolsets=audits`) for fixes, open questions, and recheck results.
3. Before publishing ANY revised article or writing any live redirect (`write_redirect`), run `evaluate_rules`, run `publish_content` (`preview: true`), show warnings and preview, and wait for explicit human "yes". Ban silent `force: true`.
4. Verify fixes with a targeted `audit_page` or scoped `start_audit` (`selected_page_urls`) rather than re-crawling the whole site unnecessarily.
```

### Step 5: Set Up Recurring Monthly Audits

Use Frase's built-in recurring audits rather than external cron reminders:

**Via MCP (`?toolsets=audits`):**
```
1. Before setting `repeat: true`, confirm with the user and warn them that `repeat: true` executes run 1 immediately, emails the site owner, and (for a whole-site repeat) replaces any existing live whole-site monthly audit; a single-page repeat (`selected_page_urls: [url]`) keeps its own scope beside other monthly audits.
2. Call `start_audit` with `site_id`, `type`, and `repeat: true` (optional `selected_page_urls` for a focused commercial watchlist).
3. `list_audits` (`site_id`) lists active recurring audits.
4. `audit_repeats` (hosted `?toolsets=audits`) manages them with `action: "list"` (`site_id`), `"stop"` (`repeat_id`), or `"run"` (`repeat_id`, confirm before running now).
```

**Via CLI:**
```bash
frase audit start --site-id <id> --type full --repeat
frase audit repeats --site-id <id>
frase audit run-repeat <repeat-id>
frase audit stop-repeat <repeat-id>
```

## Score Ladder

- **80-100:** Good
- **60-79:** Fair
- **40-59:** Needs work
- **0-39:** Poor

Audits are strictly per site; never compare scores across different domains.

## Compounding Loop Handoffs

- **Upstream:** Site readiness flags from `frase-site-briefing` or unexplained ranking/citation drops from `frase-ai-visibility`.
- **Downstream:** Redirect cleanup in `frase-cms-publishing` (`write_redirect`), copy/structure upgrades in `frase-content-optimization` / `frase-geo-optimization`, and rebuilt commercial pages in `frase-studio`.
