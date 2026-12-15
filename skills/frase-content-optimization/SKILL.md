---
name: frase-content-optimization
description: "Score and optimize content for SEO and GEO performance using Frase: SERP-based scoring, prioritized suggestions, and iterative improvement. Works via MCP or CLI."
---

# Frase Content Optimization

This skill teaches you how to score and optimize content for SEO and GEO performance using Frase. Frase analyzes your content against top SERP competitors and provides actionable suggestions.

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`)

## Prerequisites

- Frase MCP server connected OR `frase` CLI installed (`npx @frase/cli`)
- `FRASE_API_KEY` environment variable set (get from https://next.frase.io/settings/api-keys), or run `frase login` once
- Existing content to optimize (use `list_content` / `frase content list`)

## Workflow

### Step 1: Start Optimization

**Via MCP:**
```
1. Use `start_optimization` with EXACTLY ONE of content_id or content_name.
   It returns the optimization ID
2. Frase analyzes the content against top SERP competitors
3. Poll `get_job_status` with that optimization ID and type `optimization` until analysis completes
```

**Via CLI:**
```bash
frase optimize start --content-id <id>
frase job status <job-id>               # poll until ready
```

### Step 2: Review Score and Suggestions

**Via MCP:**
```
1. Use `get_optimization` with the optimization ID
2. Review:
   - Status, suggestion count and applied count
   - Individual suggestions, each with an ID, a type and a priority (high, medium, low)
   - Whether each suggestion is Pending, Applying or Applied
   (the optimization does not carry a score; the article's SEO, GEO and E-E-A-T scores are on `get_content`)
```

**Via CLI:**
```bash
frase optimize get <optimization-id>
frase optimize get <optimization-id> --json   # full details
```

### Step 3: Apply Suggestions Selectively

**Not all suggestions are equal.** Prioritize based on impact.

**Via MCP:**
```
1. Apply high-priority suggestions first using `resolve_optimization` with action `apply` and:
   - id: the optimization session ID
   - suggestion_id: the specific suggestion ID to apply (apply one at a time)
   It runs in the background: poll `get_optimization` until the suggestion shows Applied
2. Re-score after applying suggestions (Step 4)
3. Skip low-priority suggestions that would compromise readability
```

**Via CLI:**
```bash
frase optimize apply <optimization-id> --suggestion <suggestion-id>
```

Each run returns a handful of suggestions (typically 3 to 5) of these types:
- add section: add a missing section
- expand section: add depth to an existing section
- update stats: refresh numbers and facts
- add FAQ: add an FAQ block
- improve meta: update the title or description
- add internal links: add internal links
- update heading: restructure a heading

Use the priority on each suggestion to decide the order.

### Step 4: Re-Score After Changes

An optimization session has no score. Scores belong to the article.

**Via MCP:**
```
1. Use `rescore_content` with the content_id once per round of edits
   (rate limited; it uses no articles or audit pages)
2. Use `get_content` to read seo_score, geo_score and eeat_score
3. If still below your target, run `start_optimization` again and apply more suggestions
4. A few rounds is usually enough; stop when the gains get small
```

**Via CLI:** after `frase optimize apply`, poll `frase optimize get <optimization-id>` until the suggestion shows Applied (the scores are saved then), then read them:
```bash
frase content get <id> --json   # seo_score, geo_score, eeat_score
```
For edits made any other way, re-score with MCP `rescore_content`; `frase optimize start` opens a new optimization, not a re-score.

### Step 5: Dismiss Irrelevant Suggestions

**Via MCP:**
```
1. Use `resolve_optimization` with action `dismiss` to dismiss a whole optimization session whose suggestions don't apply (it dismisses every suggestion in it)
```

**Via CLI:**
```bash
frase optimize dismiss <optimization-id>
```

### Step 6: Cross-Content Insights

**Via MCP:**
```
1. Use `get_optimization_insights` (option: `days`) for learning data from past optimization outcomes,
   showing which optimization types work best
```

**Via CLI:**
```bash
frase optimize insights --site-id <id>
```

## Score Interpretation

The app reads every score on one ladder:

| Score Range | Meaning | Action |
|-------------|---------|--------|
| 80-100 | Good | Publish confidently. Minor tweaks only. |
| 60-79 | Fair | Apply the high-priority suggestions. |
| 40-59 | Needs work | Major revision needed. Consider regenerating from a fresh brief. |
| 0-39 | Poor | Start over with research and a new brief. |

A good working target is 70 or more, and 80 or more for high-value keywords. That is advice, not a rule the platform enforces. What the platform does enforce is your content rules at publish time.

## Changing an Existing Article

- `content_revision` runs a reviewed revision of an article: action `start` with goal `improve_scores` or `rewrite`, then `get`, `cancel` or `apply`. It never publishes; reuse the same `idempotency_key` on retries. Listed only on the hosted endpoint https://next.frase.io/api/mcp, it still runs by name on the npm server. The CLI has `frase content revisions start|get|cancel|apply`.
- A Frase article page returns a `content_id`: change it with `content_revision`, not `update_content`.
- Before writing or rewriting, call `brand` with action `context` (and optional `site_id`, `topic`) for the brand voice, terminology and approved sections. Use `brand` with action `terminology` and `text` to check text against brand terms.

## Key Principles

1. **Score before publishing**: never publish un-optimized content
2. **Apply selectively**: prioritize high-impact suggestions
3. **Re-score after changes**: verify improvements
4. **Don't over-optimize**: readability matters more than a perfect score
5. **Use insights**: patterns across content reveal systemic issues
6. **SEO + GEO together**: optimize for both traditional search and AI engine citation

## Common Mistakes

- Applying ALL suggestions blindly (some may hurt readability)
- Optimizing once and never re-checking after edits
- Ignoring meta tags (quick win with high SEO impact)
- Chasing a perfect score (readability matters more than the last few points)
- Not using insights to spot recurring issues across content
- Ignoring GEO score (AI engines increasingly drive traffic)
