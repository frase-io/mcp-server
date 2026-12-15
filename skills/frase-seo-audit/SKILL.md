---
name: frase-seo-audit
description: "Run and interpret SEO/GEO audits using Frase: site crawls, scoring, site health, cannibalization detection, and prioritized fix workflows. Works via MCP or CLI."
---

# Frase SEO & GEO Audit

This skill teaches you how to run and interpret site audits using Frase, covering SEO scoring, GEO scoring, site health, cannibalization, and internal link analysis.

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`)

## Prerequisites

- Frase MCP server connected OR `frase` CLI installed
- `FRASE_API_KEY` set (get from https://next.frase.io/settings/api-keys), or run `frase login` once
- A site registered in Frase (check: `list_sites` / `frase sites list`)

## Workflow

### Step 1: Run a Full Site Audit

Site health, cannibalization and link analysis all read from a completed audit, so run one first.

**Via MCP:**
```
1. Use `start_audit` with site_id and type: "full" (types: full, quick, technical, section).
   It uses audit pages up to max_pages (default set by the server), or 1 per selected_page_urls entry
2. Poll `get_job_status` until the audit completes
3. Use `get_audit` (with include_pages) to retrieve the results
```

**Via CLI:**
```bash
frase audit start --site-id <id> --type full
frase job status <audit-id>             # poll until ready
frase audit get <audit-id>
```

For ONE live page, use `audit_page` with the URL (optional `keyword`). It returns SEO, GEO and E-E-A-T scores and issues, uses 1 audit page, and imports nothing. To edit or optimize that page in Frase, bring it in with `import_content`.

### Step 2: Check Site Health

**Via MCP:**
```
1. Use `get_site_health` with site_id to get:
   - Health score (0-100) from the latest completed audit
   - Technical, content and GEO averages
   - Issue counts by severity and page statistics
   (a site with no completed audit answers "run an audit first")
```

**Via CLI:**
```bash
frase health overview --site-id <id>
frase health issues --site-id <id>
```

### Step 3: Check for Cannibalization

Pages competing for the same keywords hurt each other's rankings.

**Via MCP:**
```
1. Use `get_cannibalization` with the audit_id (from `list_audits` or `get_audit`)
2. Review keyword groups where multiple pages compete
```

**Via CLI:**
```bash
frase health cannibalization --site-id <id>
```

### Step 4: Review Audit Results

```
1. Sort the issues by severity, and weigh them against the traffic each page gets
2. Check SEO and GEO scores per page
3. Export for spreadsheet analysis:
   - MCP: `export_audit` with format: "csv"
   - CLI: frase audit export <id> --format csv
```

### Step 5: Analyze Internal Links

**Via MCP:**
```
1. Take page ids from `get_audit` (with include_pages)
2. Use `get_link_graph` with a page_id: that page's inbound and outbound links, link depth and authority
   (the site-wide orphan summary is on the CLI and API)
```

**Via CLI:**
```bash
frase health links --site-id <id>                    # site summary: orphans, dead ends, top authority
frase health links --site-id <id> --page-id <page-id>   # one page's links
```

### Step 6: Prioritize Fixes

**Fix content issues before technical issues**: content fixes typically have higher ROI.

Priority order:
1. **High-traffic pages with low SEO/GEO scores**: immediate impact
2. **Cannibalization conflicts**: consolidate or differentiate competing pages
3. **Pages with declining rankings**: prevent further traffic loss
4. **Content gaps**: missing topics that competitors cover
5. **Orphan pages**: add internal links
6. **Technical issues**: broken links, slow load times, missing meta tags
7. **Thin content**: pages with very little text on competitive topics

### Step 7: Fix and Re-Audit

**Via MCP:**
```
1. For content issues: `start_optimization` → `get_optimization` → `resolve_optimization` with action `apply`
2. For missing content: `create_brief` → `generate_content` → optimize → publish
3. For a drafted fix on one audited page, `get_audit_resolution` (hosted endpoint only) reads its fixes, open questions and recheck results
4. Re-run audit: `start_audit` again and compare scores
```

**Via CLI:**
```bash
frase optimize start --content-id <id>
frase optimize apply <opt-id> --suggestion <sug-id>
frase audit start --site-id <id>        # re-audit after fixes
```

## Interpreting Scores

The app reads every 0-100 score (SEO, GEO, health) on one ladder:

- **80-100:** Good
- **60-79:** Fair
- **40-59:** Needs work
- **0-39:** Poor

Audits are per site: judge each site on its own and never compare scores across domains.

## Recurring Audits

Run audits monthly to catch regressions.

**Via MCP:**
```
1. `start_audit` with repeat: true starts a monthly audit in Frase (do not schedule it yourself)
   For chosen pages: `start_audit` with selected_page_urls and repeat: true
2. `list_audits` with site_id also lists the site's recurring audits
3. `audit_repeats` with action `list` (site_id), `stop` (repeat_id) or `run` (repeat_id, runs one now)
   `audit_repeats` is listed only on the hosted endpoint https://next.frase.io/api/mcp, and still runs by name on the npm server
```

**Via CLI:**
```bash
frase audit start --site-id <id> --repeat
frase audit repeats --site-id <id>
frase audit run-repeat <repeat-id>
frase audit stop-repeat <repeat-id>
```

## Key Principles

1. **Audit first**: health, cannibalization and links all read from a completed audit
2. **Fix cannibalization early**: it's a silent traffic killer
3. **Content before technical**: content fixes have higher traffic impact
4. **Prioritize by traffic**: fix high-traffic pages first
5. **Re-audit after fixes**: verify improvements before moving on
6. **Regular audits**: run monthly (see Recurring Audits)
