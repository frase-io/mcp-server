---
name: frase-content-optimization
description: "Diagnose why a page underperforms and revise content for SEO, GEO, and conversion lift using Frase: root-cause diagnosis, default content_revision workflow, optional suggestion optimization, bounded revision loops, and brand voice alignment. Works via MCP or CLI."
---

# Frase Content Optimization: Root-Cause Diagnosis to Revision

This skill teaches you how to diagnose **why** a page underperforms and revise it for Google rankings, AI search citations, and buyer conversions. Never blindly stuff keywords to chase a score.

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`).

## Tool Availability

- **Default (`basics` + `grow`, listed out of the box):** `list_sites`, `list_content`, `get_content`, `content_revision` (hosted; primary edit path for Frase articles), `rescore_content`, `evaluate_rules`, `brand`, `traffic`, `list_performance_alerts`, `get_ai_visibility`, `list_cms_posts`, `publish_content`, `get_job_status`.
- **Requires `?toolsets=improve` (or `FRASE_MCP_TOOLSETS=basics,grow,improve`):** `start_optimization`, `get_optimization`, `resolve_optimization`, `list_optimizations`, `get_optimization_insights`, `republish_content`, `toggle_content_monitoring`, `get_monitoring_status`, `generate_hero_image`.
- **Requires `?toolsets=audits`:** `get_cannibalization`, `audit_page`.
- **Fallback rule:** If `start_optimization` or `resolve_optimization` is not listed in your session, use the default-listed **`content_revision`** tool (hosted `grow`) to revise Frase articles directly, or ask the user to enable `?toolsets=improve` (`https://next.frase.io/api/mcp?toolsets=grow,improve` or `FRASE_MCP_TOOLSETS=basics,grow,improve`) rather than guessing or failing silently.

## Prerequisites

- Frase MCP server connected OR `frase` CLI installed (`npx @frase/cli`).
- For stdio/CLI: `FRASE_API_KEY` set (from https://next.frase.io/settings/api-keys) or signed in via `frase login`.
- Target article located via `list_content` (`frase content list`) and target `site_id` confirmed via `list_sites`.

## Workflow

### Step 1: Diagnose Root Cause Before Editing a Single Word

Never open an optimization run before confirming **why** the page is underperforming:

```
1. Call `traffic` with `site_id`:
   - `action: "gsc_pages"` with `search` (filter by path/URL substring and verify the returned URL matches your target page; `gsc_pages` does not accept `page_url` or position bounds)
   - `action: "gsc_queries"` with `page_url` (or `min_position: 8`, `max_position: 20` for striking-distance queries)
   - `action: "bing_pages"` and `"bing_queries"` with `search` to check Bing Search rankings, CTR, and ChatGPT/Copilot grounding visibility (offer `connect_link` with `provider: "bing"` if disconnected)
   - `action: "ga4_pages"` to check sessions vs `key_events` (conversion leaks)
   - `action: "ai_referrals"` to see whether AI assistants already drive high-intent traffic here
2. Call `list_performance_alerts` with `site_id` to catch decay or lost-citation alerts.
3. Call `get_ai_visibility` with `view: "pages"`, `site_id`, and `page_url` to inspect whether AI engines cite or skip this page.
4. Check `list_content` and `list_cms_posts` (`site_id`) for cannibalization (multiple URLs fighting over the same query).
```

Classify the primary failure mode first:
- **CTR problem (high impressions, strong position, low CTR):** Sharpen title (`<= 60` chars), meta description (`<= 155` chars), H1 buyer promise, and opening 3 lines.
- **Depth / Information Gain problem (positions 8 to 20, thin differentiation):** Add 3 concrete Information Gain elements missing from the top 10 (pricing/ROI math, comparison tables, honest tradeoffs, verified customer proof) plus 40 to 60 word extractable answer blocks under question H2/H3s.
- **Freshness / decay or lost AI citation:** Update stale stats/screenshots, verify crawler access (see `frase-geo-optimization` / `frase-ai-visibility`), and tighten structured `faqs`.
- **Cannibalization:** Consolidate competing pages into one canonical winner instead of optimizing two duplicates.
- **Conversion leak (high traffic, zero GA4 key events):** Rework above-the-fold proof, buyer objections, and CTA clarity before chasing extra TOFU keywords.

### Step 2: Load Brand Voice & Verified Facts

Before making any revision:
```
1. Call `brand` with `action: "context"` (pass `site_id` and `topic`) to load tone, positioning, and approved sections.
2. Call `brand` with `action: "terminology"` with `site_id` and draft `text` to catch banned or inconsistent product terms.
3. On FraseCMS sites, check `studio_page` (`action: "facts"`, `site_id`) so every product fact stays verified.
```

### Step 3: Revise With `content_revision` (Primary Default Path)

A Frase article page returns a `content_id`. **Always edit Frase articles with `content_revision`, not `update_content`**, so revisions stay reviewed, structured, and safe.

**Via MCP (default hosted `grow`):**
```
1. Call `content_revision` with `action: "start"`, `content_id`, `goal`: `"improve_scores"` or `"rewrite"` (`instructions` is required when `goal: "rewrite"`), and a required `idempotency_key` (reuse the same key on retries).
2. Poll `content_revision` with `action: "get"` (`content_id`, `run_id`) until the revision is ready for review, and read `source_revision`, `candidate_revision`, and `review_revision` from the response.
3. Review the proposed changes carefully (verify zero AI clichés, zero fabricated numbers, and clean 40 to 60 word direct answers).
4. Call `content_revision` with `action: "apply"` (`content_id`, `run_id`, `source_revision`, `candidate_revision`, `review_revision`, and `idempotency_key`) to save the revision to the draft (it never publishes live), or `action: "cancel"` to discard it.
5. Call `rescore_content` once after `content_revision` (`action: "apply"`), then read updated `seo_score`, `geo_score`, and `eeat_score` via `get_content`.
```

**Via CLI:**
```bash
frase content revisions start --content-id <content-id> --goal improve_scores --idempotency-key <key>
frase content revisions get --content-id <content-id> --run-id <run-id>
# Pass source_revision, candidate_revision, and review_revision returned by `get`:
frase content revisions apply --content-id <content-id> --run-id <run-id> --idempotency-key <key> --source-revision <src-rev> --candidate-revision <cand-rev> --review-revision <rev>
```

### Step 4: Optional Suggestion-Driven Optimization (`?toolsets=improve`)

If `?toolsets=improve` is enabled and you want granular SERP suggestion cards:

**Via MCP:**
```
1. Call `start_optimization` with EXACTLY ONE of `content_id` or `content_name`.
2. Poll `get_job_status` with the optimization ID and `type: "optimization"` until ready.
3. Call `get_optimization` to inspect each suggestion (`id`, `type`, `priority`: `high`, `medium`, `low`; status `Pending`, `Applying`, or `Applied`).
   - Suggestion types: add section, expand section, update stats, add FAQ, improve meta, add internal links, update heading.
4. Apply only high-impact suggestions that preserve readability using `resolve_optimization` (`action: "apply"`, `id`, `suggestion_id`, one at a time). Poll `get_optimization` until status shows `Applied`.
5. Dismiss irrelevant sessions with `resolve_optimization` (`action: "dismiss"`, `id`).
6. Score refresh rule (no ambiguity):
   - When `resolve_optimization` (`action: "apply"`) finishes and shows `Applied`, Frase automatically recalculates and saves the updated scores on the article. Read them directly with `get_content`.
   - Call `rescore_content` (once per round, rate limited) only after manual edits, `content_revision` applies, or any edit path outside `resolve_optimization`.
```

**Via CLI:**
```bash
frase optimize start --content-id <id>
frase optimize get <optimization-id>
frase optimize apply <optimization-id> --suggestion <suggestion-id>
frase content get <id> --json
```

### Step 5: Bounded Loop Cap & Score Interpretation

**Hard loop cap:** Run at most **2 revision passes** per article, and **stop early if the score delta is under 3 points**. Over-optimizing degrades voice, creates repetitive keyword phrasing, and hurts both conversion and AI citation trust.

| Score Range | Meaning | Action |
|-------------|---------|--------|
| 80-100 | Good | Strong floor; verify Information Gain and CRO clarity, then prepare publish review. |
| 60-79 | Fair | Run 1 targeted pass addressing the Step 1 root cause. |
| 40-59 | Needs work | Run a focused structural revision or rebuild from a fresh brief. |
| 0-39 | Poor | Re-research intent and rebuild from a new brief (`frase-content-pipeline`). |

A 75+ SERP score is a **floor, never the finish line**. Real differentiation and buyer clarity win clicks, conversions, and citations.

### Step 6: Pre-Review Self-Audit & Safe Republish

Before pushing any updated article live:
1. Run the **6-point Pre-Review Self-Audit** (sharp 3-line hook, clear ICP/CTA, zero fabricated stats, clean meta + 40 to 60 word direct answers + tables + FAQs, zero cannibalization, clean `evaluate_rules`).
2. Call `evaluate_rules` (`content_id`) and fix any error-severity violations.
3. Preview via `publish_content` (`preview: true`) or show exact applied changes before `republish_content`, and wait for explicit human **"yes"**. Never pass `force: true` silently.

### Step 7: Cross-Content Learning (`?toolsets=improve`)

Call `get_optimization_insights` (optional `days`) to learn which suggestion types produce the strongest gains across your library, and track the 28-day ranking/CTR/conversion delta via `traffic`.

## Compounding Loop Handoffs

- **Upstream:** Striking-distance queries (`min_position: 8`, `max_position: 20`) and low-CTR money pages from `frase-site-briefing`, or decay alerts from `list_performance_alerts`.
- **Downstream:** Safe publish/republish via `frase-cms-publishing` and 28-day tracking via `frase-site-briefing` / `frase-ai-visibility`.
