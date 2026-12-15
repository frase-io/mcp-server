---
name: frase-competitive-intelligence
description: Deep competitive analysis, opportunity detection, and topic clustering using Frase. Analyze competitors, score opportunities, and organize content into topical clusters. Works via MCP or CLI.
---

# Frase Competitive Intelligence

This skill teaches you how to analyze competitors, detect content opportunities, and organize topics into clusters using Frase.

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`)

## Prerequisites

- Frase MCP server connected OR `frase` CLI installed (`npx @frase/cli`)
- `FRASE_API_KEY` environment variable set (get from https://next.frase.io/settings/api-keys), or run `frase login` once
- A Frase site. Connecting Google Search Console gives opportunity detection more to work with

## Workflow

### Step 1: Analyze a Competitor Page

Crawl any URL and analyze it against SERP competitors.

**Via MCP:**
```
1. Use `start_competitive_analysis` with:
   - url: the page URL to analyze (required)
   - competitor_urls: array of up to 3 competitor URLs for direct comparison (optional)
   - site_id: associate with a tracked site (optional)
   - location_name: location for localized SERP results (optional, use `search_locations` to find exact values)
   - industry: industry context for more targeted analysis (optional)
2. This is async; poll with `competitive_analysis` with action `get` using the returned ID as `id`
3. Returns gap analysis:
   - Missing topics the competitor covers that you don't
   - Thin sections where you need more depth
   - Structural gaps (missing FAQs, tables, comparison sections)
   - Content quality comparison
```

**Via CLI:**
```bash
frase competitive analyze "https://competitor.com/their-article"
```

### Step 2: Get Detailed Analysis

**Via MCP:**
```
1. Use `competitive_analysis` with action `get` and the analysis ID as `id`
2. Review detailed findings:
   - Topic coverage comparison (your content vs theirs)
   - Word count and depth analysis
   - Heading structure comparison
   - Internal/external link analysis
```

**Via CLI:**
```bash
frase competitive get <analysis-id>
frase competitive get <analysis-id> --json   # full details
```

### Step 3: List Past Analyses

**Via MCP:**
```
1. Use `competitive_analysis` with action `list` and site_id
2. Review historical competitive analyses
3. Track how competitors evolve over time
```

**Via CLI:**
```bash
frase competitive list --site-id <id>
```

### Step 4: Detect Opportunities

Frase unifies opportunity detection from multiple signals: GSC data, competitor gaps, content decay, and programmatic patterns.

**Via MCP:**
```
1. Use `list_opportunities` with:
   - site_id: your site ID
   - view: "quick-wins" | "growth" | "strategic" | "all" (optional filter, default: "all")
2. Each opportunity includes a composite score:
   - Impact (35%): traffic potential via CTR modeling by position
   - Effort (25%): implementation difficulty
   - Speed (20%): estimated time to rank
   - Strategic (20%): business value alignment
3. Views filter by effort level:
   - quick-wins: low effort, proven demand
   - growth: medium effort, validated gaps
   - strategic: high effort, high reward
```

**Via CLI:**
```bash
frase opportunities list --site-id <id>
frase opportunities list --site-id <id> --view quick-wins
frase opportunities list --site-id <id> --view growth
frase opportunities list --site-id <id> --view strategic
```

### Step 5: Act on Opportunities

**Via MCP:**
```
1. Use `get_opportunity` with the opportunity ID for full details
2. When the person wants a content brief, use `create_from_opportunity`:
   - Pulls in keyword data, competitor analysis, and gap insights
   - Creates a pre-populated brief ready for content generation
3. When the person wants a page, tool, comparison, article or page set, use `build_from_opportunity`
   with the opportunity ID and `format` (page, tool, comparison, article or programmatic_set):
   - A page, tool or comparison is drafted in the site editor for the person to review; nothing is published
   - A comparison's competitor values come from their own pages, each with its source and the day it was read
   - An article or page set returns a link to start it
   - Calling it again returns the same build
4. Follow the content pipeline: generate → optimize → publish
```

**Via CLI:**
```bash
frase opportunities get <opportunity-id>
frase opportunities create-brief <opportunity-id>
frase opportunities build <opportunity-id> --format page
# Then follow the content pipeline:
frase content create --brief-id <new-brief-id>
frase optimize start --content-id <content-id>
```

### Step 6: Organize with Topic Clusters

Group content into topical clusters for authority building.

**Via MCP:**
```
1. Use `topic_cluster` with action `list` to see existing topic clusters
2. Use `write_cluster` with action `create` and:
   - name: cluster name (required)
   - description, seed_keywords: what the cluster covers (optional)
   - site_id: associate with a site (optional)
3. Use `write_cluster` with action `assign` to add content to a cluster:
   - cluster_id: the cluster ID
   - content_id or brief_id: what to assign
4. Use `write_cluster` with action `set_pillar`, cluster_id and content_id to make an assigned article the cluster's pillar
5. Use `topic_cluster` with action `suggest` and site_id for AI-powered cluster suggestions
```

**Via CLI:**
```bash
frase cluster list --site-id <id>
frase cluster create "Content Marketing" --site-id <id>
frase cluster assign <cluster-id> --content-id <id>
frase cluster suggest --site-id <id>      # AI-powered suggestions
```

## Opportunity Scoring Methodology

| Factor | Weight | What It Measures |
|--------|--------|------------------|
| Impact | 35% | Traffic potential: CTR modeling by current/target position, search volume |
| Effort | 25% | Implementation difficulty: content exists? competitors strong? |
| Speed | 20% | Time to rank: domain authority vs competition, keyword difficulty |
| Strategic | 20% | Business value: commercial intent, conversion potential |

**Composite score:** higher means a better opportunity.

## Cluster Strategy

Topic clusters build topical authority:

```
                    ┌────────────────┐
                    │  Pillar Page   │
                    │ "SEO Guide"   │
                    └───────┬────────┘
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
     ┌────────────┐ ┌────────────┐ ┌────────────┐
     │ Supporting  │ │ Supporting  │ │ Supporting  │
     │ "On-Page"  │ │ "Technical" │ │ "Link      │
     │            │ │            │ │  Building"  │
     └────────────┘ └────────────┘ └────────────┘
```

- **Pillar pages** cover a broad topic comprehensively
- **Supporting pages** dive deep into subtopics
- Internal links connect supporting pages to pillar and vice versa
- Clusters signal topical authority to search engines and AI engines

## Key Principles

1. **Analyze competitors regularly:** the SERP landscape changes constantly
2. **Act on quick wins first:** low effort, high impact opportunities compound
3. **Use clusters for authority:** scattered content dilutes topical signals
4. **Create from opportunities:** let data drive content creation, not guesses
5. **Track competitor evolution:** re-analyze quarterly to catch shifts
6. **Connect clusters to GEO:** topical authority improves AI citation rates
