---
name: frase-dashboards
description: Build a dashboard from a Frase site's own data (AI visibility and Search Console trends, share of voice, platform breakdown, top queries and pages) as one self-contained HTML page. Use when the user asks for a dashboard, report, chart or trend of their Frase data. Works via the Frase MCP server.
---

# Frase Dashboards

This skill teaches you how to turn a Frase site's data into a dashboard a person can read at a glance: which tools to call, how to lay the page out, and the rules that keep a chart from saying something the data does not.

**Works with:** the Frase MCP server. The time-series tool, `get_metric_series`, is listed on the hosted endpoint (`https://next.frase.io/api/mcp`); on the npm/stdio server it is not listed but still runs if you call it by name. The same data is on the API at `GET /api/v1/analytics/series`.

## Prerequisites

- Frase MCP server connected
- A site in the account (`list_sites`)
- For search panels: Google Search Console connected to that site
- For AI visibility panels: at least one tracked prompt on that site

## Step 1: Pick one site and one period

1. Call `list_sites`. If there is more than one site and the user has not named one, ask which.
2. Settle the period. Default to 90 days. `get_metric_series` takes 1-180 days.

A dashboard is for **one site**. Scores and traffic are not comparable across domains, so do not put two sites on one chart or rank them against each other. For several sites, build one dashboard each.

## Step 2: Fetch the data

Call these in parallel. Each feeds named panels; skip a call whose panels you are not building.

| Call | Panels it feeds |
|---|---|
| `get_metric_series` `source: "ai_visibility"` | AI visibility trend, per-platform trend, mentions and citations over time |
| `get_metric_series` `source: "gsc"` | Clicks and impressions trend, CTR and position trend |
| `get_ai_visibility` with `site_id` and the same `days` (max 90) | Headline numbers, share of voice vs competitors, platform breakdown, tracked prompts |
| `traffic` with action `gsc_overview` and the same `days` | Search headline numbers with change vs the previous period |
| `traffic` with action `gsc_queries` (`page_size: 100`, `sort_by: "impressions"`) | Top queries, striking-distance queries |
| `traffic` with action `gsc_pages` (`page_size: 50`) | Top pages |
| `get_alerts`, `list_performance_alerts` | "Needs attention" list |

Use `granularity: "week"` for periods over 90 days, or when the daily line is too noisy to read.

The series reaches back 180 days; `get_ai_visibility` and `traffic` actions `gsc_queries` and `gsc_pages` stop at 90. When the period is longer than 90 days, label the snapshot panels "last 90 days" so they are not read as covering the whole chart.

## Step 3: Read the series

`get_metric_series` returns a fenced `json` block:

```json
{"columns":["date","clicks","impressions","ctr_pct","position"],"rows":[
["2026-11-01",1234,56789,2.17,12.3],
["2026-11-02",null,null,null,null]
]}
```

- `columns[0]` is always `date` (ISO; for weekly rows, the Monday the week starts on). Every row lines up with `columns`.
- `gsc` columns: `clicks`, `impressions`, `ctr_pct`, `position`.
- `ai_visibility` columns: `visibility_score` (0-100), `share_of_voice_pct`, `checks`, `mentions`, `citations`, then one `score_<platform>` column per platform measured in the period. The platform columns vary by site: read them from `columns`, never assume a fixed list.
- Parse the block as JSON and embed it in the page as data. Do not retype numbers by hand.
- The lines under the block say how each column was computed. Use them for axis labels and footnotes.

If the result has no `json` block, the source has no data for the period; the text says why. Show that panel's empty state (Step 6) instead of an empty chart.

## Step 4: Lay out the page

Build the layout that matches what the user asked for. If they asked for "a dashboard" with no more detail, build the first and offer the second.

### AI visibility

1. **Headline row**: visibility score, share of voice, appearance rate, citation rate, from `get_ai_visibility`. State the period beside them.
2. **Visibility score trend**: line of `visibility_score` (0-100) over time. One line.
3. **Share of voice**: horizontal bars, the brand and each competitor from the Share of Voice Breakdown, sorted high to low, the brand's bar marked.
4. **By platform**: one small line chart per `score_<platform>` column, all on the same 0-100 scale, in a grid. Do not overlay eight lines on one chart. Next to it, the Platform Breakdown table (checks, mention rate, citation rate).
5. **Mentions and citations**: two lines or bars over time from the `mentions` and `citations` columns.
6. **Tracked prompts**: table of prompt, status and score. Prompt text in this table is shortened by the tool; call `tracked_prompt` with action `get` only for prompts the user wants in detail.
7. **Needs attention**: open alerts from `get_alerts`, newest first.

### Search performance

1. **Headline row**: clicks, impressions, CTR, average position, each with its change vs the previous period, from `traffic` with action `gsc_overview`.
2. **Clicks and impressions**: two lines over time. They differ by orders of magnitude: use two stacked charts sharing the date axis, not one chart with two y-axes.
3. **Position**: line over time with the axis inverted (1 at the top) and labelled so.
4. **Top queries** and **Top pages**: tables with clicks, impressions, CTR, position.
5. **Striking distance**: queries at positions 8-20 with high impressions: the ones a small improvement moves onto page one. Sort by impressions.
6. **Needs attention**: `list_performance_alerts`.

## Step 5: Rules for honest charts

These are what separate a dashboard from a decoration. Follow all of them.

1. **A null is a gap.** A row of nulls is a day nothing was measured. Break the line there. Never plot it as zero, never interpolate across it without saying so, and never drop the row so the dates close up.
2. **Zero is a measurement.** `clicks: 0` with impressions is a real zero. Plot it.
3. **The last few Search Console days are incomplete.** Google reports with a 2-3 day lag, so the series usually ends in nulls or low values. Say so in a footnote rather than letting it read as a drop.
4. **No AI answer is not a miss.** A prompt or platform with no measurement has no score. Show a dash, not 0.
5. **Name the score what it is.** `visibility_score` is a 0-100 score, not a percentage. The Frase app's "Visibility" figure is a different number: the share of answers that mention the brand. Title the trend "Visibility score (0-100)" and never put a % sign on it.
6. **Weekly rows are summaries.** For `ai_visibility`, weekly scores are the mean of the week's daily values weighted by checks. Label the chart "weekly average".
7. **Position goes down when it gets better.** Invert the axis and say which way is good.
8. **Start count axes at zero.** Clicks, impressions, mentions, citations and bar charts start at 0. Score and position lines may use a tighter range if the axis is labelled.
9. **Say what and when.** Every page states the site, the period, and the date it was built. Every chart has a title that names its metric and unit.
10. **One site per chart.** See Step 1.
11. **Do not invent a cause.** If visibility fell, show that it fell. Only state a reason when the data on the page shows it.

## Step 6: Output

Produce **one self-contained HTML file**: inline CSS, inline JavaScript, the fetched data embedded as a JSON object, no build step. If your environment can publish or preview a page (for example Claude artifacts), use that; otherwise write the file and tell the user where it is.

- Draw charts with inline SVG, or with one charting library loaded from a public CDN if your environment allows it. A page that needs no network to render is the safer default.
- Make it readable at phone width: panels stack in one column, tables scroll sideways inside their own container.
- Support light and dark with `prefers-color-scheme`. Keep text contrast at 4.5:1 or better and do not rely on colour alone to tell series apart; label lines directly where you can.
- Give every panel an empty state that says what is missing and how to fix it: "Search Console is not connected for this site" or "No prompts are tracked yet, add some with `create_prompt`."
- Put the full numbers behind every chart in a table or a hover/focus tooltip, so nothing on the page is unverifiable.

If the user wants plain text instead, give the headline numbers and the top tables as markdown, and describe each trend in one sentence with its start value, end value and the dates.

## If `get_metric_series` is not available

On an older server the call fails with an unknown-tool error. Build the page from the snapshot tools only (headline numbers, share of voice, platform breakdown, top queries and pages), leave the trend charts out, and tell the user that trends need the hosted endpoint. Do not fake a trend from two numbers.

## Refreshing

The page is a snapshot. To update it, run the same calls again and rebuild; keep the layout and replace the embedded data. If the user wants it on a schedule, say so plainly: this skill builds the page on request.
