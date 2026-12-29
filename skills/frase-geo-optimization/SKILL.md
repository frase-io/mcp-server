---
name: frase-geo-optimization
description: "Optimize content for AI engine citation (GEO/AEO) using Frase: real LLM retrieval mechanics, 40-60 word extractable answer blocks, crawler access checks, aligned gap diagnosis, default content_revision edits, and rule-gated publishing. Works via MCP or CLI."
---

# Frase GEO & AEO Optimization: Real LLM Citation Mechanics

This skill teaches you how to engineer pages so AI search engines (ChatGPT, Perplexity, Claude, Google Gemini, Google AI Overviews, Microsoft Copilot, Grok, DeepSeek) retrieve, ground, and link to your site in their answers.

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`).

## Tool Availability

- **Default (`basics` + `grow`, listed out of the box):** `list_sites`, `get_ai_visibility` (overview and `view: "pages"`), `tracked_prompt` (`list`, `get`, `suggest`), `create_prompt`, `get_alerts` (pass `site_id`), `list_performance_alerts` (pass `site_id`), `brand`, `list_content`, `get_content`, `content_revision` (hosted; required edit path for Frase articles), `rescore_content`, `evaluate_rules`, `publish_content`, `write_cms_post`, `studio_page` (hosted; inspect `markdown`), `traffic`.
- **Requires `?toolsets=ai_visibility` (or `FRASE_MCP_TOOLSETS=basics,grow,ai_visibility`):** `get_insights`, `get_competitors`, `get_crawler_logs`, `answers_questions`, `update_prompt`, `get_citation_formula`, `get_industry_benchmark`.
- **Requires `?toolsets=improve` (or `FRASE_MCP_TOOLSETS=basics,grow,improve`):** `start_optimization`, `get_optimization`, `resolve_optimization`, `get_optimization_insights`, `republish_content`.
- **Fallback rule:** If a tool is not listed in your session, tell the user to enable `?toolsets=ai_visibility,improve` (for example `https://next.frase.io/api/mcp?toolsets=grow,ai_visibility,improve` or `FRASE_MCP_TOOLSETS=basics,grow,ai_visibility,improve`), or use the default-listed workflow (`get_ai_visibility`, `tracked_prompt`, `content_revision`, `evaluate_rules`, `publish_content` with `preview: true`) rather than guessing or failing silently.

## Prerequisites

- Frase MCP server connected OR `frase` CLI installed (`npx @frase/cli`).
- For stdio/CLI: `FRASE_API_KEY` set (from https://next.frase.io/settings/api-keys) or signed in via `frase login`.
- Target `site_id` confirmed via `list_sites`.

## How LLMs Actually Retrieve and Cite Content

Traditional SEO ranks a whole document; AEO/GEO wins **chunk-level extraction and attribution**. AI engines retrieve passages, verify entities, and synthesize answers from content that is structurally effortless to ground:

1. **Chunk-level extractability:** Place a self-contained **40 to 60 word direct answer** immediately under every question-based H2/H3. A passage must make full sense if quoted out of context.
2. **Explicit entity naming:** Name the product, category, buyer role, and exact criteria clearly in the answer block. Avoid vague pronouns ("it", "this tool", "they") that break attribution when chunked.
3. **Structured evidence:** Use clean HTML comparison tables, concrete pricing/ROI math, candid tradeoffs ("when another option fits better"), and concise bulleted criteria. Never fabricate statistics or quotes.
4. **Machine-readable parity:** On FraseCMS posts (`write_cms_post`), populate `faqs` (emits `FAQPage` JSON-LD automatically), `authors` (E-E-A-T), and `related_post_ids`. On FraseCMS designed pages, run `studio_page` (`action: "markdown"`) to verify what AI crawlers and agents actually read.
5. **Crawler access first:** A perfectly structured page still earns zero citations if AI bots cannot fetch it. Check `get_crawler_logs` (or `frase aiv crawlers --site-id <id>`) to confirm GPTBot, OAI-SearchBot, PerplexityBot, ClaudeBot, and Google-Extended are crawling the URL without 403/404/5xx blocks.

## Workflow

### Step 1: Baseline Visibility, Page Citations, and Crawler Access

**Via MCP:**
```
1. Call `get_ai_visibility` with `site_id` for overall visibility, mentions vs linked citations, and engine breakdown.
2. Call `get_ai_visibility` with `site_id`, `view: "pages"`, and `page_url` (or `cluster_id`) to see page-level citations.
3. Call `tracked_prompt` with `action: "list"` (`site_id`) to see monitored buyer prompts.
4. Call `traffic` with `site_id` (`action: "bing_pages"` and `"bing_queries"` with optional `search`, plus `"ai_referrals"`) to check Bing Search indexing and rankings (a key upstream grounding signal for ChatGPT and Microsoft Copilot; offer `connect_link` with `provider: "bing"` if disconnected).
5. If `?toolsets=ai_visibility` is enabled:
   - Call `get_crawler_logs` (`site_id`) to verify AI bots (GPTBot, OAI-SearchBot, PerplexityBot, ClaudeBot, Google-Extended) are successfully crawling your target URLs.
   - Call `answers_questions` (`site_id`, `view: "unanswered"`) to pull real first-party buyer questions worth answering directly on the page.
```

**Via CLI:**
```bash
frase aiv overview --site-id <id>
frase aiv prompts --site-id <id>
frase aiv crawlers --site-id <id>
frase answers questions --site-id <id> --view unanswered
```

### Step 2: Diagnose Citation Gaps (Standardized Gap Taxonomy)

If `?toolsets=ai_visibility` is enabled, call `get_insights` (organization-scoped; filter findings to this site's domain/prompts) and `get_competitors` (`site_id`). Every gap in Frase maps to one of four exact types (consistent with `frase-ai-visibility`):

| Gap Type | What It Means | Exact Fix |
|----------|---------------|-----------|
| `content_gap` | A competitor is cited with a dedicated page and your site lacks coverage or depth | Create or substantially expand a dedicated commercial page (`frase-content-pipeline` / `frase-studio`) |
| `authority_gap` | Your brand is mentioned without a linked citation, or a competitor shows stronger proof | Add first-party data, verified facts, concrete benchmarks, author credentials (`authors`), and sourced claims |
| `entity_gap` | Missing entities, terminology, or structured schema needed to connect your brand to the topic | Add explicit entity definitions, `faqs` JSON-LD, clean comparison tables, and topic-cluster internal links (`related_post_ids`) |
| `citation_gap` | Your page covers the topic but AI engines fail to extract and link it | Rewrite H2/H3 openings into 40 to 60 word self-contained answer blocks, fix crawler blocks, and verify `studio_page` (`action: "markdown"`) readability |

**Via CLI:**
```bash
frase aiv insights --site-id <id>
frase aiv competitors --site-id <id>
```

### Step 3: Revise Frase Articles Using `content_revision` (Not `update_content`)

Before editing, load brand voice and terminology rules with `brand` (`action: "context"`, `site_id`), and check revised draft text with `brand` (`action: "terminology"`, `text`, `site_id`).

- **Primary path (default hosted `grow`):** For Frase Content articles (`content_id`), always use **`content_revision`** (`action: "start"` -> `"get"` -> `"apply"`), never raw `update_content`. Structure edits around:
  - 40 to 60 word self-contained direct answers right under question H2/H3s.
  - Explicit entity naming + claim-and-evidence sentences backed by verified facts or real sources.
  - Clean HTML comparison tables with candid tradeoffs.
  - Structured FAQ answers targeting real `answers_questions` demand.
- **Optional path (`?toolsets=improve`):** Run `start_optimization` -> `get_optimization` -> `resolve_optimization` (`action: "apply"`, one `suggestion_id` at a time, polling until `Applied`).
- **Bounded loop cap:** Cap revisions at **2 passes** (or stop when score delta `< 3`). Call `rescore_content` once after `content_revision` (`action: "apply"`), then check `geo_score` via `get_content`. (After `resolve_optimization` finishes `Applied`, scores are already saved on `get_content`.)
- **FraseCMS Markdown parity check:** For FraseCMS designed pages, inspect `studio_page` (`action: "markdown"`, `origin: "hosted"` or `"headless"`) to verify clean extraction.

### Step 4: Mandatory 6-Point Pre-Review Self-Audit & Safe Publish

**Ironclad safety gate:** Never call `publish_content` live without running `evaluate_rules`, running `publish_content` (`preview: true`), showing scores/warnings/preview to the user, and getting explicit human **"yes"**.

```
1. Complete the 6-point Pre-Review Self-Audit:
   - Sharp 3-line hook with zero generic fluff
   - Clear ICP and non-leaky CTA
   - 100% verified facts / sourced proof (zero fabricated stats)
   - Meta title/description, 40 to 60 word direct answers, comparison tables, `faqs` JSON-LD, internal links
   - Zero keyword cannibalization
   - Clean `evaluate_rules` (`content_id`) with zero error-severity blockers
2. Run `publish_content` with `preview: true` (dry run) and show the user the preview, scores, and any rule warnings.
3. Wait for explicit human "yes" in the conversation.
4. Publish via `publish_content` (or `republish_content` if applying a single optimization card, or two-step `bulk_cms_posts` `review_required` -> `approval_codes` / `studio_publish` with `confirmed: true` for FraseCMS).
   - **Ban silent `force: true`:** Never pass `force: true` unless you showed every warning and the user explicitly approved overriding them.
```

### Step 5: Verify Recovery & Monitor

```
1. AI search re-indexing is not instant; check progress over the following days/weeks.
2. Call `get_ai_visibility` (`site_id`, and `view: "pages"`, `page_url`) to verify citation lift.
3. Call `get_alerts` with `site_id` to catch new or lost citations immediately.
4. Track high-intent visits from AI assistants with `traffic` (`action: "ai_referrals"`, `site_id`).
```

## GEO Score Ladder

- **80-100:** Good (strong floor; monitor citations and maintain freshness)
- **60-79:** Fair (run 1 targeted extractability and proof pass)
- **40-59:** Needs work (restructure headings, 40 to 60 word answers, tables, and FAQs)
- **0-39:** Poor (rebuild structure around verified evidence and real buyer questions)

## Compounding Loop Handoffs

- **Upstream:** Lost citation alerts from `frase-ai-visibility` or unanswered buyer demand from `frase-site-briefing` (`answers_questions`).
- **Downstream:** Safe publishing in `frase-cms-publishing` (with `faqs` JSON-LD, `authors`, `related_post_ids`) and ongoing recovery tracking in `frase-ai-visibility`.
