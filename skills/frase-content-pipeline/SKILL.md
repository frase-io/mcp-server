---
name: frase-content-pipeline
description: "End-to-end 0.1% content pipeline using Frase: brand grounding, anti-cannibalization, single-pass research, Information Gain brief guardrails, generation, revision, 6-point self-audit, rule-gated publish preview, and AI visibility tracking. Works via MCP or CLI."
---

# Frase Content Pipeline: Research to Revenue-Grade Publish

This skill runs Frase's full content lifecycle like a top-0.1% Head of Growth: commercial intent first, zero cannibalization, zero AI slop, real AEO/GEO citation mechanics, and ironclad publish safety gates.

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`).

## Tool Availability

- **Default (`basics` + `grow`, listed out of the box):** `list_sites`, `brand`, `list_content`, `list_cms_posts`, `studio_page` (hosted), `start_research`, `research_session`, `analyze_serp`, `get_search_intent`, `create_brief`, `get_brief`, `get_brief_status`, `update_brief`, `generate_content`, `get_content`, `get_content_status`, `content_revision` (hosted), `rescore_content`, `evaluate_rules`, `list_cms_connections`, `publish_content`, `tracked_prompt`, `create_prompt`, `get_ai_visibility`, `get_job_status`.
- **Requires `?toolsets=competitors`:** `analyze_competitors` (only if `start_research` leaves a specific competitor gap).
- **Requires `?toolsets=improve`:** `start_optimization`, `get_optimization`, `resolve_optimization`, `generate_hero_image`, `toggle_content_monitoring`.
- **Requires `?toolsets=ai_visibility`:** `get_insights`, `answers_questions`.
- **Fallback rule:** If a tool is not listed in your session, tell the user the exact `?toolsets=` group to enable (for example `https://next.frase.io/api/mcp?toolsets=grow,improve,ai_visibility` or `FRASE_MCP_TOOLSETS=basics,grow,improve,ai_visibility`), or use the default-listed alternative (`content_revision` instead of `start_optimization` for Frase articles; `start_research` + `research_session` instead of `analyze_competitors`) rather than guessing or failing silently.

## Prerequisites

- Frase MCP server connected OR `frase` CLI installed (`npx @frase/cli`).
- For stdio/CLI: `FRASE_API_KEY` set (from https://next.frase.io/settings/api-keys) or signed in via `frase login`.
- Target `site_id` confirmed via `list_sites`.

## Non-Negotiable Pre-Write Mandate

Before creating any brief or URL:

1. **Commercial intent check:** Confirm the topic serves pipeline or high-intent buyer demand (comparison, `alternatives`, migration, use case, pricing, integration, or unanswered buyer question). Do not default to generic top-of-funnel glossary fluff while commercial gaps exist.
2. **Load brand voice & verified facts:**
   - Call `brand` (`action: "context"`, `site_id`; CLI `frase brand context --site-id <id>`) to load tone, positioning, and terminology rules before outlining; later pass your draft body to `brand` (`action: "terminology"`, `text`, `site_id`; CLI `frase brand terminology --text "..." --site-id <id>`) to check for banned terms.
   - On FraseCMS sites, call `studio_page` (`action: "facts"`, `site_id`) so every product claim uses verified business facts.
3. **Prevent keyword cannibalization:**
   - Check `list_content`, `list_cms_posts` (`site_id`), and on FraseCMS `studio_page` (`action: "list"`, `site_id`).
   - If a live URL already targets this query or intent, **upgrade or consolidate that URL** (switch to `frase-content-optimization`) instead of creating a competing sibling.

## Workflow

### Step 1: Single-Pass Research (No Redundant Research Burn)

Call `start_research` **once** and reuse its `research_session_id` in Step 2. Do not run `start_research`, `analyze_serp`, `get_search_intent`, and `analyze_competitors` in Step 1 and then start a second `start_research` in Step 2.

**Via MCP:**
```
1. Call `start_research` ONCE with `query` and `site_id` (required). For non-English or regional markets, pass `language`, `country`, and `location_code`.
2. Poll `get_job_status` (`type: "research"`) until complete.
3. Call `research_session` with `action: "get"` and the `research_session_id` to inspect findings, competitor coverage, questions, and sources.
4. Only call supplemental `analyze_serp` or `get_search_intent` if a specific SERP or intent detail is still missing after inspecting the research session.
```

**Via CLI:**
```bash
frase research start "your topic" --site-id <id>
frase research get <research-session-id>
```

### Step 2: Build an Information Gain Brief (Never Match SERP Average)

Hitting a 75+ SERP score is a **floor, never the finish line**. Matching the top 10 produces derivative slop that neither humans nor LLMs cite.

Before finalizing the brief, define **3 concrete Information Gain elements** missing from current top 10 results:
- Concrete pricing/ROI math or an honest side-by-side comparison table.
- Candid tradeoffs ("when a competitor is the better fit") that earn immediate buyer and LLM trust.
- Verified customer proof, first-party data, or real buyer questions from `answers_questions` / `studio_page` (`action: "facts"`).

**Hard bans:** No generic AI throat-clearing ("In today's fast-paced digital landscape..."), no fabricated statistics or quotes, no identical boilerplate intros across sibling posts, and no expiring year labels in evergreen slugs or FAQs unless explicitly requested.

**Via MCP:**
```
1. Call `create_brief` using the `research_session_id` from Step 1 (do NOT run `start_research` again):
   - `content_type`: pick the most specific of `blog_post`, `page`, `faq`, `glossary`, `comparison`, `pillar`, `how_to`, `landing`, `listicle`, `case_study`, `tutorial`, `news`, `product_update`, `data_report`, `event`, `resource`, `alternative`, `tool_review`.
   - `target_word_count`: optional; omit for the content type's recommended length.
2. Poll `get_job_status` (`type: "brief"`) until `ready`, then read the full outline with `get_brief`.
3. Call `update_brief` BEFORE generating content to inject:
   - `audience_context`: exact ICP, buyer stage, and conversion goal.
   - `topic_guardrails`: the 3 Information Gain elements, brand terminology rules, hard anti-slop bans, and required AEO/GEO structure (40 to 60 word direct answers under every question-based H2/H3, explicit entity naming, comparison tables, and structured FAQ section).
```

**Via CLI:**
```bash
frase brief create "target keyword" --type comparison --site-id <id>
frase brief status <brief-id>
frase brief get <brief-id>
```

### Step 3: Generate Draft From the Guardrailed Brief

**Via MCP:**
```
1. Call `generate_content` with `brief_id`.
2. Poll `get_job_status` (or `get_content_status`) until generation finishes.
3. Call `get_content` to inspect the draft body, meta title/description, and baseline `seo_score` / `geo_score`.
```

**Via CLI:**
```bash
frase content create --brief-id <brief-id>
frase content status <content-id>
frase content get <content-id>
```

### Step 4: Targeted Revision (Max 2 Passes)

Focus edits on Information Gain, extractable 40 to 60 word answer blocks, comparison tables, and genuine coverage gaps rather than keyword stuffing:

- **Primary path (default hosted `grow`):** Use `content_revision` on Frase articles (`content_id`). Apply focused revisions, then call `rescore_content` (CLI `frase content rescore <id>`) and inspect updated scores with `get_content`.
- **Optional path (`?toolsets=improve`):** Use `start_optimization` -> `get_optimization` -> `resolve_optimization` (`action: "apply"`, one `suggestion_id` at a time, polling until `Applied`, which saves updated scores automatically) -> `get_content`. (Only call `rescore_content` (CLI `frase content rescore <id>`) after `content_revision` or manual edits.)
- **Hard loop cap:** Run at most **2 revision passes**, and stop early if score delta is under 3 points and quality is strong.
- **Score ladder:** 80 to 100 Good, 60 to 79 Fair, 40 to 59 Needs work, 0 to 39 Poor. Aim for 75+ as a baseline floor alongside genuine differentiation.

### Step 5: Mandatory 6-Point Pre-Review Self-Audit Gate

Before showing the draft to the user or proposing publish, silently audit and fix any P0/P1 issues:

1. **Hook & clarity:** Do the opening 3 lines earn buyer attention with specific pain and zero generic throat-clearing?
2. **ICP & conversion:** Is the target buyer unmistakable, with a clear, non-leaky conversion CTA?
3. **Factual & brand grounding:** Does every number and claim match verified brand facts, live SERP research, or user-supplied proof? Zero fabricated statistics or quotes?
4. **SEO + AEO/GEO structure:** Crisp title (`<= 60` chars) and meta (`<= 155` chars), 40 to 60 word direct answers under question H2/H3s, clean comparison tables, FAQ section, and internal links to real live URLs?
5. **No cannibalization:** Confirmed no competing live URL was duplicated?
6. **Rule gate clean:** Ran `evaluate_rules` (`content_id`) and fixed every error-severity violation?

### Step 6: Rule-Gated Preview & Human-Approved Publish

**Ironclad safety gate:** Never call `publish_content` live without running `evaluate_rules`, running `publish_content` (`preview: true`), showing scores/warnings/preview to the user, and getting explicit human **"yes"**.

**Via MCP:**
```
1. Call `list_cms_connections` with `site_id` to confirm the target CMS (`frase_cms`, `wordpress`, `webflow`, `sanity`, or `wix`).
2. Call `evaluate_rules` with `content_id`. Fix any error-severity violations (`rules_blocked`) before proceeding.
3. Call `publish_content` with `content_id`, `destination`, `site_id`, and `preview: true` (dry run).
4. Present the user with: scores (`seo_score`, `geo_score`), rule evaluation warnings (if any), target URL/destination, and the preview summary.
5. Wait for explicit human "yes" in the conversation.
6. Call `publish_content` without `preview: true`.
   - **Ban silent `force: true`:** Never pass `force: true` unless you showed every warning-level rule violation and the user explicitly approved overriding them.
7. Confirm the published URL.
```

**Via CLI:**
```bash
frase rules evaluate --content-id <id>
frase publish <content-id> --site-id <id> --cms frase_cms --preview
frase publish <content-id> --site-id <id> --cms frase_cms
```

### Step 7: Set Up Post-Publish AI Visibility & Watching

```
1. Check existing tracked prompts with `tracked_prompt` (`action: "list"`, `site_id`) or ask for ideas with `tracked_prompt` (`action: "suggest"`, `site_id`).
2. Create a buyer-intent prompt with `create_prompt` (`prompt_text`, `target_brand`, `site_id`). Pass `platforms` with the engines you want that your plan includes (`chatgpt`, `perplexity`, `claude`, `gemini`, `google_ai`); without it, only ChatGPT and Perplexity are tracked. Check `get_usage` if unsure of prompt allowance.
3. Track results with `get_ai_visibility` (`view: "pages"`, `site_id`, `page_url`) and, to catch content decay, turn on watching for the page with `toggle_content_monitoring`. Automatic fixes (Scale and up, `toggle_auto_optimization` in `frase-cms-publishing`) is a separate step that puts fixes into the article; ask the person first.
```

## Compounding Loop Handoffs

- **Upstream:** Revenue opportunities from `frase-site-briefing` (`get_next_actions`), `frase-competitive-intelligence` (`create_from_opportunity`), or unanswered buyer questions (`answers_questions`).
- **Downstream:** `frase-cms-publishing` (structured CMS fields + watching), `frase-ai-visibility` (Lost Citation Rescue), and `frase-atomization` (repurpose proven winners after traffic/conversion validation).
