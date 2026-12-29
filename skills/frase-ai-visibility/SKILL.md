---
name: frase-ai-visibility
description: "Track and improve brand visibility across AI search engines using Frase: overview and per-page citations, prompt discovery, mentions vs linked citations by buying stage, Lost Citation Rescue loop, crawler diagnostics, and safe publish gates. Works via MCP or CLI."
---

# Frase AI Visibility: Tracking & Lost Citation Rescue

This skill teaches you how to monitor brand visibility across AI search engines, distinguish **brand mentions** from **linked citations** by buying stage, and execute the **Lost Citation Rescue** closed loop.

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`).

## Tool Availability

- **Default (`basics` + `grow`, listed out of the box):** `list_sites`, `get_usage`, `get_ai_visibility` (overview and `view: "pages"`), `tracked_prompt` (`list`, `get`, `suggest`), `create_prompt`, `get_alerts` (pass `site_id`), `list_performance_alerts` (pass `site_id`), `get_metric_series` (hosted), `traffic` (`ai_referrals`, `bing_overview`, `bing_pages`, `bing_queries`, `connect_link`), `content_revision` (hosted), `rescore_content`, `evaluate_rules`, `publish_content`, `brand`.
- **Requires `?toolsets=ai_visibility` (or `FRASE_MCP_TOOLSETS=basics,grow,ai_visibility`):** `update_prompt`, `get_competitors`, `get_insights`, `get_crawler_logs`, `answers_questions`, `get_industry_benchmark`, `get_citation_formula`.
- **Requires `?toolsets=improve` (or `FRASE_MCP_TOOLSETS=basics,grow,improve`):** `start_optimization`, `get_optimization`, `resolve_optimization`, `republish_content`.
- **Fallback rule:** If a tool is not listed in your session, tell the user to enable `?toolsets=ai_visibility,improve` (for example `https://next.frase.io/api/mcp?toolsets=grow,ai_visibility,improve` or `FRASE_MCP_TOOLSETS=basics,grow,ai_visibility,improve`), or use the default-listed workflow (`get_ai_visibility`, `tracked_prompt`, `get_alerts`, `list_performance_alerts`, `content_revision`, `evaluate_rules`, `publish_content` with `preview: true`) rather than guessing or failing silently.

## Prerequisites

- Frase MCP server connected OR `frase` CLI installed (`npx @frase/cli`).
- For stdio/CLI: `FRASE_API_KEY` set (from https://next.frase.io/settings/api-keys) or signed in via `frase login`.
- Target `site_id` confirmed via `list_sites`.
- **Check live plan limits dynamically:** Call `get_usage` (or read live API responses) to check your workspace's prompt allowance and available AI search engines. Never assume or hardcode plan tier limits.

## Supported AI Search Engines

Frase monitors visibility across **ChatGPT, Perplexity, Claude, Google Gemini, Google AI Overviews, Microsoft Copilot, Grok, and DeepSeek** (exact active engines depend on your workspace plan; check `get_usage`).

## Mentions vs. Linked Citations (Buying-Stage Lens)

Always separate **brand mentions** from **linked citations** when diagnosing results:

- **Brand mention only (no link):** The AI engine recognizes your brand entity, but grounded its claim on another domain (often a review site, comparison blog, or competitor). High-leverage fix: add concrete first-party proof, pricing/comparison tables, and structured FAQs on your own commercial URL (`authority_gap` / `citation_gap`).
- **Linked citation:** The AI engine links directly to your URL, driving high-converting `ai_referrals` traffic.
- **Prioritize by buying stage:** Track and defend **BOFU commercial prompts first** ("best [category] for [ICP]", "[YourBrand] vs [Competitor]", "[Competitor] alternatives", pricing and migration questions) before broad educational prompts.

## Workflow

### Step 1: Check Overview, Page Citations, and Trends

**Via MCP:**
```
1. Call `get_usage` to confirm prompt and engine allowances when planning new tracking.
2. Call `get_ai_visibility` with `site_id` for overall visibility score, appearance rate, citation rate, share of voice, and per-engine breakdown (mentions vs citations).
3. Call `get_ai_visibility` with `site_id`, `view: "pages"`, and `page_url` (or `cluster_id`, `days`: 7 to 90) to inspect which exact URLs win or lose citations.
4. Call `get_metric_series` (hosted default) with `source: "ai_visibility"` and `site_id` for time-series trends, plus `traffic` (`action: "ai_referrals"`, `"bing_overview"`, `"bing_pages"`, and `"bing_queries"` with optional `search`, `site_id`) to tie citations to real visits and verify Bing Search indexing (strongly correlated with ChatGPT and Microsoft Copilot grounding; offer `traffic` `action: "connect_link"` with `provider: "bing"` if disconnected).
```

**Via CLI:**
```bash
frase aiv overview --site-id <id>
frase traffic ai-referrals --site-id <id>
```

### Step 2: Discover and Set Up Buyer-Intent Prompts

**Via MCP:**
```
1. Call `tracked_prompt` with `action: "list"` and `site_id` to inspect existing monitored prompts.
2. Call `tracked_prompt` with `action: "suggest"` and `site_id` (default `grow`) to generate high-intent prompt suggestions from your site's positioning and search data.
3. Call `create_prompt` (default `grow`) with:
   - `site_id` (required UUID from `list_sites`)
   - `prompt_text` (1 to 1,000 chars; prioritize BOFU comparison, alternatives, and buyer-objection queries)
   - `target_brand` (your brand name)
   - `frequency`: `"daily"` (default)
   - `platforms`: optional engine subset (`chatgpt`, `perplexity`, `claude`, `gemini`, `google_ai`, `grok`, `copilot`, `deepseek`); defaults to ChatGPT and Perplexity when omitted
4. Use `update_prompt` (`?toolsets=ai_visibility`) to pause, archive, or edit a prompt (prompts are archived rather than deleted).
```

**Via CLI:**
```bash
frase aiv prompts --site-id <id>
frase aiv prompt suggest --site-id <id>
frase aiv prompt create "What is the best SEO and GEO platform for B2B SaaS?" --brand "YourBrand" --site-id <id> --platforms chatgpt perplexity google_ai
frase aiv prompt update <prompt-id> --status paused
```

### Step 3: Read Site-Scoped Alerts & Diagnose Gaps

**Always pass `site_id` on alert calls** so multi-site workspaces never leak another client's alerts:

```
1. Call `get_alerts` with `site_id` (optional `unread_only`, `limit`; note org-wide alerts with `site_id: null` may also appear alongside this site's alerts) for gained/lost citations, gained/lost mentions, visibility shifts, competitor overtakes, and AI crawler spikes.
2. Call `list_performance_alerts` with `site_id` (`status: "unresolved"`; CLI `frase analytics alerts --site-id <id> --status unresolved`) for lost-citation and decay to-dos tied to specific content items.
3. Call `tracked_prompt` with `action: "get"` and prompt `id` (CLI `frase aiv prompt-results <id>`) to inspect which engines cite you, which skip you, and which competitor URLs won the citation.
4. If `?toolsets=ai_visibility` is enabled, call `get_insights` (organization-scoped; filter findings to this site's domain/prompts) and `get_competitors` (`site_id`).
```

**Standardized Gap Taxonomy (`get_insights`, aligned with `frase-geo-optimization`):**
- `content_gap`: A competitor is cited with a dedicated URL and your site lacks coverage or depth -> create or expand the target page.
- `authority_gap`: Your brand is mentioned without a linked citation, or a competitor holds stronger evidence -> add first-party data, sourced claims, verified facts, and author attribution.
- `entity_gap`: Missing entities or schema connecting your brand to the category -> add explicit entity definitions, `faqs` JSON-LD, comparison tables, and cluster links.
- `citation_gap`: Your page exists and covers the topic, but AI engines fail to extract it -> add 40 to 60 word direct answer blocks, clean comparison tables, and fix any crawler/markdown issues.

### Step 4: Execute the Lost Citation Rescue Loop

Whenever `get_ai_visibility`, `get_alerts`, or `list_performance_alerts` flags a lost citation or visibility drop, run this exact 5-step rescue loop:

1. **Check AI crawler access and Bing indexing first:**
   - If `?toolsets=ai_visibility` is enabled, call `get_crawler_logs` (`site_id`) to confirm GPTBot, OAI-SearchBot, PerplexityBot, ClaudeBot, and Google-Extended are not hitting 403/404/5xx errors or `robots.txt` blocks on the dropped URL.
   - Call `traffic` (`action: "bing_pages"` and `"bing_queries"` with `site_id` and `search`) to verify whether the URL lost Bing Search impressions or rankings (a frequent upstream cause of ChatGPT and Microsoft Copilot citation drops). Fix access and indexing blockers before rewriting copy.
2. **Teardown the winning competitor answer:** Use `tracked_prompt` (`action: "get"`; CLI `frase aiv prompt-results <id>`) and `get_competitors` (`?toolsets=ai_visibility`) to see what structure, proof, comparison table, or freshness edge the newly cited competitor has.
3. **Revise with `content_revision` (not `update_content`):** Load brand voice and terminology rules via `brand` (`action: "context"`, `site_id`), and check revised draft text with `brand` (`action: "terminology"`, `text`, `site_id`). For Frase articles (`content_id`), revise via `content_revision` (`action: "start"` -> `"get"` -> `"apply"`) to add 40 to 60 word extractable answer blocks, verified proof, comparison tables, and structured FAQs (or use `start_optimization` + `resolve_optimization` if `?toolsets=improve` is enabled). Cap at 2 revision passes.
4. **Rule-gated preview & human approval (mandatory):**
   - Run the 6-point Pre-Review Self-Audit.
   - Call `evaluate_rules` (`content_id`) and fix error-severity violations.
   - Run `publish_content` with `preview: true` (dry run) and show the user the preview, scores, and any warnings.
   - Publish via `publish_content` (or `republish_content` for a single optimization card) **only after explicit human "yes"**. **Never pass `force: true` silently.**
5. **Re-verify recovery:** Give AI engines time to re-crawl and re-ground, then verify citation recovery with `get_ai_visibility` (`view: "pages"`, `site_id`, `page_url`) and `traffic` (`action: "ai_referrals"`, `site_id`).

## Compounding Loop Handoffs

- **Upstream:** Newly published articles (`frase-content-pipeline`), built FraseCMS pages (`frase-studio` -> `studio_tracking`), or site briefings (`frase-site-briefing`).
- **Downstream:** Deep passage restructuring (`frase-geo-optimization`), technical crawler remediation (`frase-seo-audit`), or competitive wedge capture (`frase-competitive-intelligence`).
