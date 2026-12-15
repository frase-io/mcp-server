---
name: frase-ai-visibility
description: Track and improve brand visibility across AI search engines (ChatGPT, Perplexity, Claude, Google AI Overviews, Copilot, Grok, DeepSeek, Gemini) using Frase. Works via MCP or CLI.
---

# Frase AI Visibility (GEO/AEO)

This skill teaches you how to track and improve brand visibility across AI search engines using Frase, covering GEO (Generative Engine Optimization) and AEO (Answer Engine Optimization).

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`)

## Prerequisites

- Frase MCP server connected OR `frase` CLI installed (`npx @frase/cli`)
- `FRASE_API_KEY` environment variable set (get from https://next.frase.io/settings/api-keys), or run `frase login` once
- A Frase site with published content
- The number of AI platforms you can track depends on your plan (2 on Starter, 3 on Professional, 5 on Scale, 8 on Enterprise)

## What is AI Visibility?

AI search engines increasingly answer user queries directly instead of showing links. **AI Visibility** tracks whether these platforms cite YOUR content in their responses.

Frase can monitor citations across **8 platforms** (your plan sets how many you track):
- ChatGPT
- Perplexity
- Claude
- Google AI Overviews
- Microsoft Copilot
- Grok
- DeepSeek
- Gemini

## Workflow

### Step 1: Check Current Visibility

**Via MCP:**
```
1. Use `get_ai_visibility` with site_id to see overall metrics:
   - Visibility score, appearance rate and citation rate
   - Share of voice vs competitors
   - A per-platform breakdown (checks, mentions, citations) and your tracked prompts
2. For a trend over time, use `get_metric_series` with source `ai_visibility`
   (listed on the hosted endpoint https://next.frase.io/api/mcp; it still runs by name on the npm server)
```

**Via CLI:**
```bash
frase aiv overview --site-id <id>
```

### Step 2: Set Up Monitoring

Track specific keywords and queries that matter to your business.

**Via MCP:**
```
1. Use `tracked_prompt` with action `list` to check existing monitored queries
2. Use `create_prompt` with:
   - site_id: required site UUID from `list_sites`; ask the user to choose if it is unknown
   - prompt_text: a natural question users might ask AI engines (required, 1 to 1,000 chars)
     Example: "What is the best SEO tool for content optimization?"
   - target_brand: your brand name to track visibility for (required)
     Example: "Frase"
   - frequency: "daily" (default) or "weekly"
   - platforms: optional list of chatgpt, perplexity, claude, gemini, google_ai, grok, copilot, deepseek.
     If you omit it, a new prompt checks ChatGPT and Perplexity. Your plan limits how many you can use
3. Frase monitors this query across the selected AI platforms
4. It tracks whether your brand/content is cited in responses
```

**Via CLI:**
```bash
frase aiv prompt create "What is the best SEO tool for content optimization?" --brand "Frase" --site-id <id>
frase aiv prompts --site-id <id>        # list all monitored prompts
```

Monitor at least:
- Your primary product/service keywords
- Comparison queries ("X vs Y")
- "Best of" and recommendation queries
- Questions your target audience asks

### Step 3: Analyze Results

**Via MCP:**
```
1. Use `tracked_prompt` with action `get` and a prompt `id` to see:
   - Which AI platforms cite you (and which don't)
   - What competitors are cited instead
   - The result history for that prompt
2. Use `get_insights` for recommendations from your AI search data
   (`update_prompt` pauses, archives or edits a prompt; prompts cannot be deleted)
3. Use `get_competitors` to see competitor visibility
```

**Via CLI:**
```bash
frase aiv insights --site-id <id>
frase aiv competitors --site-id <id>
```

### Step 4: Read Alerts

**Via MCP:**
```
1. Use `get_alerts` (options: `unread_only`, `limit`) to see changes such as:
   - New or gained citations and mentions
   - Lost citations and mentions
   - Visibility increases and decreases
   - A competitor overtaking you
   - Spikes in AI crawler activity
```

**Via CLI:**
```bash
frase aiv alerts --site-id <id>
```

### Step 5: Improve Visibility (GEO Optimization)

When AI engines don't cite your content, optimize for GEO:

**Via MCP:**
```
1. Use `start_optimization` on the relevant content
2. Focus on GEO-specific suggestions:
   - Add structured claims with citations
   - Include statistics and data points
   - Use clear, quotable statements
   - Add FAQ sections with concise answers
   - Structure content with clear headings and summaries
3. Republish optimized content using `publish_content` (or `republish_content` to push an applied suggestion to its CMS post in place)
4. Keep monitoring: AI search results take time to change
```

**Via CLI:**
```bash
frase optimize start --content-id <id>
frase optimize get <optimization-id>     # review GEO suggestions
frase optimize apply <opt-id> --suggestion <sug-id>
frase publish <content-id> --site-id <id> --cms frase_cms   # republish after optimization
```

### Step 6: Compare Against Competitors

**Via MCP:**
```
1. Use `get_competitors` to see who appears in AI responses for your keywords
2. Analyze what competitors do differently:
   - Content structure and formatting
   - Citation density and source quality
   - Freshness and update frequency
3. Apply insights to your own content strategy
```

**Via CLI:**
```bash
frase aiv competitors --site-id <id>
frase competitive analyze "https://competitor.com/page"
```

## Key Principles

1. **Monitor continuously**: AI search results change frequently
2. **Track competitors**: understand who gets cited and why
3. **Optimize for citations**: structure content so AI engines can quote it
4. **Multi-platform tracking**: platforms answer differently, so check each one your plan includes
5. **Patience required**: changes can take time to show up in AI answers
6. **GEO + SEO together**: work on both traditional search and AI citation

## Gap Types to Diagnose

`get_insights` classifies why a page is not cited into four gap types:

- **Content gap**: a competitor is cited with a URL and your content is weaker, so strengthen or create the page
- **Authority gap**: your brand is mentioned but not cited, and a competitor has more authority, so add data, sources and expert quotes
- **Entity gap**: missing entities or structured data, so add them and build topical authority (for example with topic clusters)
- **Citation gap**: the page should be cited but is not, so restructure with clear claims, FAQs and summaries
