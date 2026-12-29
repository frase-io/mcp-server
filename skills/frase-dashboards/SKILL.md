---
name: frase-dashboards
description: "Build an executive pipeline and action dashboard from one Frase site's data (AI visibility, per-page citations, AI referrals, GA4 key events, Google and Bing search, site-scoped alerts, and ranked next actions) as one self-contained HTML page. Works via the Frase MCP server."
---

# Frase Dashboards: Executive Pipeline & Action Brief

This skill turns one Frase site's data into an executive-ready, self-contained HTML dashboard that connects **AI visibility, organic search, AI referrals, and GA4 conversions** directly to **ranked next actions** without misleading charts or cross-site data leaks.

**Works with:** Frase MCP server (`@frase/mcp-server`).

## Tool Availability

- **Default (`basics` + `grow`, listed out of the box):** `list_sites`, `get_next_actions`, `list_opportunities`, `list_inbox`, `get_ai_visibility` (overview and `view: "pages"`), `tracked_prompt`, `traffic` (`gsc_overview`, `gsc_queries`, `gsc_pages`, `ga4_overview`, `ga4_pages`, `ai_referrals`, `bing_overview`, `bing_queries`, `bing_pages`, `connect_link`), `get_alerts` (pass `site_id`), `list_performance_alerts` (pass `site_id`; CLI `frase analytics alerts --site-id <id>`), plus hosted-only `get_metric_series` (runs by name on stdio; API equivalent `GET /api/v1/analytics/series`).
- **Optional `?toolsets=ai_visibility`:** `get_crawler_logs`, `answers_questions` (for adding AI crawler health and top unanswered buyer questions panels).
- **Fallback rule:** If `get_metric_series` is not available on an older server, build the dashboard from snapshot tools only, omit trend lines (never fabricate a trend from two endpoints), and note that time-series charts require the hosted endpoint (`https://next.frase.io/api/mcp`). If an optional `?toolsets=ai_visibility` tool is not listed, omit that panel or tell the user which group to enable.

## Prerequisites

- Frase MCP server connected (`basics,grow` default).
- One site selected via `list_sites`.
- Matching analytics integrations connected (Search Console, GA4, Bing) for their respective panels; if disconnected, show a clean empty state and offer `traffic` (`action: "connect_link"`).

## Step 1: Lock One Site and One Period (Zero Cross-Site Leakage)

1. Call `list_sites`. If multiple sites exist and the user has not named one, ask which site before pulling any data.
2. Settle the period (default: `90` days; `get_metric_series` accepts `1` to `180` days).
3. **Strict single-site isolation:** Scores, traffic, and alerts are never comparable across domains. Always pass `site_id` to **every** tool including `get_alerts` and `list_performance_alerts` (CLI `frase analytics alerts --site-id <id>`). Note that `get_alerts` may include org-wide alerts (`site_id: null`) alongside this site's alerts, so label or filter out `site_id: null` rows if building a strictly single-domain view, and verify no other domain's rows appear. For multiple sites, generate one dashboard per site.

## Step 2: Fetch All Panels in Parallel

Skip calls for panels the user did not request, but for a full executive dashboard run these in parallel (always passing `site_id`):

| Call | Panels It Feeds |
|------|-----------------|
| `get_metric_series` (`source: "ai_visibility"`, `site_id`, `days`) | AI visibility score trend, per-engine trends, mentions vs linked citations over time |
| `get_metric_series` (`source: "gsc"`, `site_id`, `days`) | Clicks and impressions trends, CTR and inverted position trends |
| `get_ai_visibility` (`site_id`, `days` max 90) | AI headline KPIs, Share of Voice vs competitors, per-engine breakdown (mentions vs citations), tracked prompts |
| `get_ai_visibility` (`site_id`, `view: "pages"`, `page_url` or `cluster_id`, `days` max 90) | Per-page AI citation performance on key commercial URLs |
| `traffic` (`action: "ga4_overview"` and `"ga4_pages"`, `site_id`, `days`) | Sessions, engaged sessions, and **GA4 key events / conversions** (spot high-traffic conversion leaks) |
| `traffic` (`action: "ai_referrals"`, `site_id`, `days`) | High-intent visits arriving from AI assistants (note referrer stripping makes count a floor) |
| `traffic` (`action: "gsc_overview"`, `site_id`, `days`) | Google Search headline KPIs with period-over-period delta |
| `traffic` (`action: "gsc_queries"`, `site_id`, `min_position: 8`, `max_position: 20`, `sort_by: "impressions"`, `page_size: 50`) | **Server-side striking-distance queries** (positions 8 to 20, sorted by impressions; never slice top-100 client-side) |
| `traffic` (`action: "gsc_pages"`, `site_id`, `page_size: 50`) | Top Google landing pages (clicks, impressions, CTR, position) |
| `traffic` (`action: "bing_overview"`, `"bing_queries"`, `"bing_pages"`, `site_id`, `days`) | Bing search visibility (valuable proxy for ChatGPT search grounding) |
| `get_alerts` (`site_id`) and `list_performance_alerts` (`site_id`, `status: "unresolved"`; CLI `frase analytics alerts --site-id <id> --status unresolved`) | Site-scoped "Needs attention" and lost-citation alerts |
| `get_next_actions` (`site_id`; CLI `frase next --site-id <id>`) and `list_opportunities` (`site_id`) | **Executive Ranked Action Panel** (pipeline-first next steps) |

Use `granularity: "week"` for periods over 90 days or when daily lines are noisy. When the chart period exceeds 90 days, explicitly label snapshot panels ("last 90 days") because `get_ai_visibility` and `traffic` snapshots cap at 90 days.

## Step 3: Parse Series Data Accurately

`get_metric_series` returns a fenced `json` block:

```json
{"columns":["date","clicks","impressions","ctr_pct","position"],"rows":[
["2026-11-01",1234,56789,2.17,12.3],
["2026-11-02",null,null,null,null]
]}
```

- `columns[0]` is always `date` (ISO; for weekly rows, Monday of that week).
- `gsc` columns: `clicks`, `impressions`, `ctr_pct`, `position`.
- `ai_visibility` columns: `visibility_score` (0 to 100), `share_of_voice_pct`, `checks`, `mentions`, `citations`, plus dynamic `score_<platform>` columns. Read platform columns directly from `columns`; never assume a fixed engine list or count.
- Embed the parsed JSON directly into the HTML; never retype numbers by hand.
- If a source returns no `json` block, render a clear empty state instead of a blank chart.

## Step 4: Executive Layout Architecture

Structure the page so a VP of Marketing or founder can move from **pipeline impact -> diagnosis -> concrete next actions** in 60 seconds:

1. **Executive Headline Strip:**
   - Revenue & conversion signals first: GA4 `key_events` + sessions (`ga4_overview`), AI Referral visits (`ai_referrals`, footnoted as a floor), AI Visibility score (0 to 100, never `%`) + citation rate, Google clicks/impressions/CTR, and Bing clicks/impressions. State the exact site and period beside every KPI.
2. **Ranked Action Panel (`get_next_actions` + `list_opportunities`):**
   - Put the top 5 revenue-ranked next steps near the top or as an unmistakable action drawer: low-CTR commercial pages, high-traffic zero-conversion pages, lost AI citations, striking-distance positions 8 to 20, and high-score BOFU opportunities.
3. **AI Visibility & Citations Section:**
   - Visibility score trend (0 to 100, single line).
   - Share of Voice horizontal bars (brand highlighted vs competitors, sorted high to low).
   - Per-engine small multiples grid (one chart per `score_<platform>` column on the same 0 to 100 scale; never stack every engine onto one unreadable chart) beside the engine breakdown table separating **mentions** from **linked citations**.
   - Mentions vs linked citations trend over time.
   - Key commercial pages citation table (`get_ai_visibility` `view: "pages"`) and tracked prompts table.
4. **Conversions, AI Referrals & Search Performance Section:**
   - **GA4 Conversions & Landing Pages table** (`ga4_pages`: sessions, engaged sessions, `key_events`) highlighting high-traffic pages with weak conversion rates.
   - **AI Referrals breakdown** (`ai_referrals` by assistant and landing page).
   - **Google Search Console trends:** stacked Clicks and Impressions charts sharing one date axis (never dual y-axes across orders of magnitude) + inverted Position trend (1 at top, labeled "lower is better").
   - **Striking-Distance Opportunities table** (server-side `min_position: 8`, `max_position: 20`, sorted by impressions) + Top Google Pages + **Bing Search summary** (`bing_overview` / `bing_pages`).
5. **Site-Scoped Needs Attention Panel:**
   - Unresolved alerts strictly scoped to this `site_id` (`get_alerts` + `list_performance_alerts`, or `frase analytics alerts --site-id <id> --status unresolved` on the CLI), newest first.

## Step 5: Rules for Honest Charts

1. **A null is a gap:** Break the line on null rows. Never plot null as `0`, never silently interpolate, and never drop null dates.
2. **Zero is a real measurement:** `clicks: 0` with positive impressions is plotted as `0`.
3. **Search Console lag:** Google lags 2 to 3 days; footnote trailing nulls/dips so they never read as traffic crashes.
4. **No AI measurement is not a miss:** Show `-`, not `0`, when a prompt or engine had no checks.
5. **Label scores truthfully:** `visibility_score` is a 0 to 100 score (never add `%`). Clearly distinguish it from appearance rate and citation rate.
6. **Label weekly summaries:** State "weekly average" on weekly `ai_visibility` series.
7. **Invert position axes:** Put position `1` at the top and explicitly label "Lower is better".
8. **Start count axes at zero:** Clicks, impressions, sessions, key events, mentions, citations, and bar charts start at `0`.
9. **State site, period, and build date** clearly in the header; name metric and unit on every chart.
10. **Never invent a cause:** Only state a driver if the data on the page proves it (for example an alert or crawler block).

## Step 6: Self-Contained HTML Output & Clean Empty States

Produce **one self-contained HTML file** (inline CSS, inline JS, embedded JSON data, inline SVG charts so it renders offline with zero build step).

- Responsive down to mobile widths (single-column stacking, horizontally scrollable tables).
- Light and dark mode via `prefers-color-scheme`, contrast `>= 4.5:1`, never rely on color alone to distinguish series.
- Every chart's exact numbers must be accessible in a table or interactive hover/focus tooltip.
- **Clean customer-facing empty states (never leak internal MCP tool names into HTML):**
  - Good: `"Search Console is not connected for this site yet. Connect Google Search Console in Frase Site Settings to unlock search trends."`
  - Good: `"No AI visibility prompts are tracked for this site yet. Add commercial prompts in Frase AI Visibility to start tracking."`
  - Bad: Never write internal tool or command names (like `create_prompt` or `traffic`) inside user-facing HTML empty-state copy.

If the user asks for plain text instead of HTML, return the headline KPIs, executive ranked action list, and top tables as clean Markdown with one-sentence trend summaries (start value, end value, dates).

## Compounding Loop Handoffs

- **Upstream:** Site selection and readiness check (`frase-site-briefing`).
- **Downstream:** Route ranked actions directly into `frase-content-optimization` (striking-distance / CTR rescue), `frase-ai-visibility` (Lost Citation Rescue), `frase-studio` (conversion-leaking commercial pages), or `frase-atomization` (amplifying top winners).
