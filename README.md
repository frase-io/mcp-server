# @frase/mcp-server

> **About this repository** — the public home of the Frase MCP server: documentation, registry metadata (server.json), changelog, and connector setup. The server is developed in the Frase private monorepo and ships as [@frase/mcp-server](https://www.npmjs.com/package/@frase/mcp-server) on npm; a hosted remote (OAuth) runs at https://next.frase.io/api/mcp. Issues and feature requests are welcome here.

> **Agent skills**: `npx skills add frase-io/mcp-server` installs the Frase agent skills (the [skills/](skills) folder, also on npm as [@frase/agent-skills](https://www.npmjs.com/package/@frase/agent-skills)).

[![npm version](https://img.shields.io/npm/v/@frase/mcp-server.svg)](https://www.npmjs.com/package/@frase/mcp-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Frase MCP Server on Glama](https://glama.ai/mcp/servers/frase-io/mcp-server/badges/score.svg)](https://glama.ai/mcp/servers/frase-io/mcp-server)
[![llms.txt verified: 100/100](https://www.frase.io/api/badge/llms-txt?score=100)](https://www.frase.io/tools/llms-txt-validator)

Connect AI agents to your Frase account. This MCP (Model Context Protocol) server exposes Frase's SEO, AEO/GEO, AI Visibility, FraseCMS, and Frase Answers platform as tools for **Claude, ChatGPT, Codex, Antigravity, Grok Build, Claude Code**, and any MCP-compatible client.

## What is MCP?

[Model Context Protocol (MCP)](https://modelcontextprotocol.io/) is an open standard that lets AI assistants connect securely to external tools and data sources. This server gives your AI assistant direct access to your Frase sites, briefs, content, audits, AI visibility data, traffic analytics, and FraseCMS publishing workflows.

## Hosted Remote Server (OAuth)

Prefer zero setup? Frase runs a hosted MCP server at `https://next.frase.io/api/mcp` (streamable HTTP with browser OAuth). Clients that support remote MCP servers connect by URL and sign in with your Frase account in the browser. No API key, no local install, and updates ship automatically.

- **Claude / Claude Desktop:** [open the official Frase connector](https://claude.ai/customize/connectors/directory/frase) and connect your Frase account.
- **ChatGPT, Codex, Antigravity, Grok Build:** add `https://next.frase.io/api/mcp` as a remote Streamable HTTP MCP server and complete the browser OAuth flow.
- **Claude Code:**

```bash
claude mcp add --transport http frase https://next.frase.io/api/mcp
```

- **Antigravity (`agy`):**

```bash
agy mcp add --type http frase https://next.frase.io/api/mcp
```

- **Any AI agent:** point it at [`https://www.frase.io/setup.md`](https://www.frase.io/setup.md) for the setup steps in one page.

To expose additional tool groups beyond the default `basics,grow` set on the hosted server, append `?toolsets=<groups>` to the URL (or send the `X-MCP-Toolsets` header):

```bash
claude mcp add --transport http frase "https://next.frase.io/api/mcp?toolsets=grow,audits,improve"
```

The options below run the server locally over stdio with an API key.

## Choosing Which Tools Your Agent Sees (`?toolsets=` & `FRASE_MCP_TOOLSETS`)

To keep client tool lists fast and focused, Frase organizes tools into 11 customer groups. By default, new connections list **`basics` + `grow`** (`basics` is always on) so agents immediately have the core loop: find demand, research, brief, draft, evaluate rules, publish on FraseCMS or connected CMS platforms, and track AI visibility and traffic. Claude Code, Codex, Cursor and Copilot CLI load a tool's details only when needed, so they list every group until you choose.

| Toolset Group | Default | What It Unlocks |
|---------------|---------|-----------------|
| `basics` | Always on | `get_next_actions`, `briefing` (hosted), `list_sites`, `create_site`, `get_usage`, `get_job_status`, `brand` |
| `grow` | Default | Opportunities (`list_opportunities`, `get_opportunity`, `create_from_opportunity`, `build_from_opportunity`, `list_inbox`, `update_opportunity`, `list_build_results` (hosted)), Research (`start_research`, `research_session`, `analyze_serp`, `get_search_intent`), Briefs (`create_brief`, `get_brief`, `get_brief_status`, `list_briefs`, `update_brief`), Content (`generate_content`, `get_content`, `list_content`, `update_content`, `get_content_status`, `regenerate_content`, `content_revision` (hosted), `import_content`, `evaluate_rules`, `rescore_content`), Publishing & FraseCMS (`list_cms_connections`, `publish_content`, `list_cms_posts`, `cms_post`, `write_cms_post`, `bulk_cms_posts`, `rehost_cms_media`, `studio_page` (code components on stdio; full tool hosted), `studio_publish` (hosted), `studio_tracking` (hosted)), Visibility & Traffic (`get_ai_visibility`, `get_alerts`, `tracked_prompt`, `create_prompt`, `list_performance_alerts`, `get_metric_series` (hosted), `traffic`) |
| `improve` | Opt-in | `list_optimizations`, `start_optimization`, `get_optimization`, `resolve_optimization`, `get_optimization_insights`, `republish_content`, `toggle_content_monitoring`, `get_monitoring_status`, `get_auto_optimization_status`, `toggle_auto_optimization`, `generate_hero_image` |
| `search_console` | Opt-in | `traffic`, `get_content_gaps`, `resolve_alert` |
| `audits` | Opt-in | `list_audits`, `start_audit`, `get_audit`, `export_audit`, `audit_page`, `audit_repeats` (hosted), `get_audit_resolution` (hosted), `get_site_health`, `get_cannibalization`, `get_link_graph` |
| `competitors` | Opt-in | `analyze_competitors`, `competitive_analysis`, `start_competitive_analysis`, `generate_brief_from_analysis`, `delete_competitive_analysis`, `search_locations`, `topic_cluster`, `write_cluster`, `backlinks` (hosted) |
| `ai_visibility` | Opt-in | `get_industry_benchmark`, `get_citation_formula`, `create_prompt`, `update_prompt`, `get_competitors`, `get_insights`, `get_crawler_logs`, `answers_questions`, `traffic` |
| `rules` | Opt-in | `rule_set`, `write_rule`, `change_rule` |
| `library` | Opt-in | `list_guarded_content`, `list_trash`, `get_content_summary`, `delete_content`, `restore_content`, `export_content`, `export_brief`, `set_source_decision` (hosted), `delete_research`, `list_content_comments`, `set_comment_status`, `bulk_set_comment_status` |
| `site_setup` | Opt-in | `cms_site`, `list_redirects` (hosted), `write_redirect` (hosted), `cms_taxonomy` (hosted), `import_cms_posts`, `get_cms_import_status` |
| `automation` | Opt-in | `content_playbook`, `playbook_run`, `content_template`, `create_template`, `extract_template`, `create_atomization`, `get_atomization`, `batch_atomize`, `export_atomization`, `list_webhooks`, `write_webhook` (hosted), `get_webhook` (hosted), `delete_webhook` (hosted) |

How to enable additional groups:

- **Hosted HTTP:** append `?toolsets=grow,audits,improve` (or `?toolsets=all`) to `https://next.frase.io/api/mcp`, or pass `X-MCP-Toolsets: grow,audits,improve`.
- **Local stdio:** pass `--toolsets grow,audits,improve` (or `--toolsets all`), or set `FRASE_MCP_TOOLSETS=grow,audits,improve`.
- **Saved workspace default:** configure your default groups in [Frase Settings](https://next.frase.io/settings/api-keys), run `frase mcp toolsets set grow,audits`, or call `PUT /api/v1/mcp/toolsets`.

Standard MCP clients validate tool calls against `tools/list`. If a workflow needs a tool outside `basics,grow`, enable its group above so the client lists it. Every tool still executes when called by name if a client permits unlisted calls.

## Quick Start (Local Stdio)

### Claude Code (CLI)

Sign in once with the Frase CLI (it prompts for your key without echoing it), then add the server with no key in the command:

```bash
npx -y @frase/cli login
claude mcp add frase -- npx -y @frase/mcp-server
```

Claude Code starts the server automatically and reuses the saved login from `frase login`.

Without the CLI, add the server in your project's `.mcp.json` (or Claude Code settings) and reference `FRASE_API_KEY` from your shell environment so your key is never pasted into command arguments or shell history:

```json
{
  "mcpServers": {
    "frase": {
      "command": "npx",
      "args": ["-y", "@frase/mcp-server"],
      "env": {
        "FRASE_API_KEY": "${FRASE_API_KEY}"
      }
    }
  }
}
```

Passing the key through `FRASE_API_KEY` keeps it out of process arguments and shell history (which other local programs can inspect). `--api-key` still works but is deprecated. On startup, the server logs the masked key and its source (`--api-key`, `FRASE_API_KEY`, `.env`, or saved login).

### Claude Desktop

1. Get your API key from [Frase Settings](https://next.frase.io/settings/api-keys).
2. Add this entry to your Claude Desktop config file:
   - **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
   - **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "frase": {
      "command": "npx",
      "args": ["-y", "@frase/mcp-server"],
      "env": {
        "FRASE_API_KEY": "sk_live_your_api_key_here",
        "FRASE_MCP_TOOLSETS": "basics,grow"
      }
    }
  }
}
```

3. Restart Claude Desktop completely so "frase" appears in your MCP servers list.

### Codex, Antigravity & Grok Build

Prefer the hosted OAuth endpoint (`https://next.frase.io/api/mcp`) whenever your client supports Streamable HTTP MCP servers. For local stdio setups, use the same `npx -y @frase/mcp-server` command with `FRASE_API_KEY` and optional `FRASE_MCP_TOOLSETS`:

```json
{
  "mcpServers": {
    "frase": {
      "command": "npx",
      "args": ["-y", "@frase/mcp-server"],
      "env": {
        "FRASE_API_KEY": "sk_live_your_api_key_here",
        "FRASE_MCP_TOOLSETS": "basics,grow"
      }
    }
  }
}
```

### Windsurf

Add to your Windsurf MCP config (`~/.codeium/windsurf/mcp_config.json`):

```json
{
  "mcpServers": {
    "frase": {
      "command": "npx",
      "args": ["-y", "@frase/mcp-server"],
      "env": {
        "FRASE_API_KEY": "sk_live_your_api_key_here"
      }
    }
  }
}
```

### Visual Studio Code with GitHub Copilot

Add to your VS Code settings (`.vscode/settings.json`):

```json
{
  "github.copilot.chat.mcpServers": {
    "frase": {
      "command": "npx",
      "args": ["-y", "@frase/mcp-server"],
      "env": {
        "FRASE_API_KEY": "sk_live_your_api_key_here"
      }
    }
  }
}
```

## Available Tools

The catalog below covers the core tools grouped by workflow. For the complete live tool list for your workspace and permissions, call `GET /api/v1/mcp/toolsets` or run `frase mcp toolsets`.

Some areas use one consolidated tool with an `action` parameter (for example `research_session`, `topic_cluster`, `write_rule`, `traffic`, `brand`, `tracked_prompt`). Single-purpose legacy names they replaced still execute when called directly; see `CHANGELOG.md` for mappings.

### Briefings, Priorities & Workspace (`basics`, always on)
- `list_sites` - List all sites in your account
- `create_site` - Create a new site to track
- `get_next_actions` - Get ranked next steps across audits, traffic, AI visibility, and opportunities for a site
- `briefing` - Get a site or page briefing combining performance, AI visibility, opportunities, and readiness (hosted)
- `brand` - Read brand voice and terminology context (`context`), check supplied draft text against brand terminology rules (`terminology` with `text`), or read a site's brand profile (`profile`)
- `brand_setup` - Change a site's brand profile with the `updated_at` that `brand action=profile` returned (`update_profile`), or propose a competitor that waits for a person to confirm it in Brand Hub (`propose_competitor`). Listed on the hosted endpoint; on this server it runs by name
- `get_usage` - Check current plan limits, remaining credits, and usage buckets before starting bulk or paid runs
- `get_job_status` - Check progress of async jobs (briefs, research, audits, content, builds)

### Opportunities & Inbox (`grow`, default)
- `list_opportunities` - List ranked content and page opportunities for a site
- `get_opportunity` - Inspect one opportunity with evidence and recommended action
- `list_inbox` - Review prioritized growth inbox items for a site
- `create_from_opportunity` - Turn an opportunity into a content brief
- `build_from_opportunity` - Build a draft FraseCMS `page`, `tool`, or `comparison` (or return a start link for `article` / `programmatic_set`) from an opportunity
- `list_build_results` - List recent opportunity build outputs and preview links (hosted, Agentic CMS)
- `update_opportunity` - Update opportunity status or dismiss an item

### Research & SERP (`grow`, default; `competitors` for competitor analysis)
- `start_research` - Start AI research on a topic (`general`, `topic`, `competitor`, or `gap`; use `analyze_serp` for SERP-only analysis)
- `research_session` - List research sessions (`list`), read findings and sources (`get`), or export (`export`)
- `analyze_serp` - Analyze search engine results for a query
- `get_search_intent` - Classify search intent for a query
- `analyze_competitors` - Analyze competitor content for a query (`?toolsets=competitors`)
- `delete_research` - Delete a research session (`?toolsets=library`)

### Briefs (`grow`, default)
- `list_briefs` - List content briefs with optional status filter
- `create_brief` - Create a new brief (with optional auto-outline generation)
- `get_brief` - Get brief details including outline and SERP data
- `get_brief_status` - Check brief generation progress
- `update_brief` - Update outline, audience context, and topic guardrails before generating
- `export_brief` - Export a brief in JSON or Markdown (`?toolsets=library`)

### Content & Revisions (`grow`, default; `library` for archive/comments)
- `list_content` - List content items with optional status filter
- `get_content` - Get content details including full body text
- `generate_content` - Generate an article draft from a brief
- `content_revision` - Start, inspect, apply, or cancel guided revisions on Frase articles (hosted; preferred edit path for Frase articles)
- `update_content` - Update content title, body, status, or meta tags
- `import_content` - Import an existing article into Frase
- `get_content_status` - Check content generation progress
- `regenerate_content` - Regenerate content from its brief (use `content_revision` for guided or reviewed edits)
- `evaluate_rules` - Evaluate an article or draft against workspace content rules before publishing
- `rescore_content` - Recalculate SEO, GEO, and E-E-A-T scores for content
- `delete_content` / `restore_content` / `export_content` - Soft delete, restore, or export content (`?toolsets=library`)

### Publishing & FraseCMS Posts (`grow`, default; `site_setup` for site config/imports/redirects)
- `list_cms_connections` - List connected CMS platforms (FraseCMS, WordPress, Webflow, Sanity, Wix) for a site
- `publish_content` - Dry-run preview (`preview: true`) or publish content to FraseCMS or a connected CMS after approval
- `list_cms_posts` - List FraseCMS blog posts with filters and performance sorting
- `cms_post` - Read a single FraseCMS post with full body, metadata, and structured fields
- `write_cms_post` - Create (default `status: "draft"`) or update a FraseCMS post including `faqs`, `authors`, and `related_post_ids`
- `bulk_cms_posts` - Bulk `publish`, `unpublish`, or `delete` FraseCMS posts (confirm before calling; handles `review_required` -> `approval_codes` for held posts)
- `rehost_cms_media` - Rehost external image URLs onto FraseCMS media storage so images do not break
- `cms_site` / `cms_taxonomy` / `import_cms_posts` / `get_cms_import_status` - Manage FraseCMS site config, taxonomy, and imports (`?toolsets=site_setup`)

### FraseCMS Page Builder (`grow`, default; flag-gated by Agentic CMS)
Three tools build, publish, and track designed pages on a FraseCMS site when Agentic CMS is enabled. On the [hosted remote server](#hosted-remote-server-oauth), all three tools are listed. On stdio, `studio_page` is listed with its three code-component actions (`components`, `validate_component`, `submit_component`) when Agentic CMS is enabled for the organization (and omitted if Agentic CMS is off or the catalog cannot be read); `studio_publish` and `studio_tracking` are hosted-only.

- `studio_page` - Read access, site design, and frame; list, read, create, and edit draft pages; generate preview links; submit for review; inspect `markdown` output for AI crawlers; read publish history, visitor `questions`, image library, collections, verified business `facts`, and code components (`components` with `include_source`, `validate_component`, `submit_component` with `base_version`)
- `studio_publish` - Publish, unpublish, roll back, move, or delete a page; add a page to the main menu or take it out; set homepage; manage collections, items, images, and verified facts. Every live or destructive call requires explicit user confirmation (`confirmed: true`)
- `studio_tracking` - Inspect and manage a FraseCMS page's AI Visibility tracking

### AI Visibility (`grow` default + `?toolsets=ai_visibility`)
- `get_ai_visibility` - Get AI visibility overview metrics or per-page citations (`view: "pages"`) across ChatGPT, Perplexity, Claude, Google Gemini, and Google AI Overviews (`grow`)
- `tracked_prompt` - List monitored AI prompts (`list`), inspect one with citations (`get`), or suggest prompts (`suggest`) (`grow`)
- `get_alerts` - List AI visibility alerts with optional `site_id` scoping (`grow`)
- `create_prompt` - Track a new AI prompt (`grow`)
- `update_prompt` - Pause, archive or edit a tracked AI prompt (`?toolsets=ai_visibility`)
- `get_competitors` - Compare AI share of voice against competitors (`?toolsets=ai_visibility`)
- `get_insights` - Get AI visibility gaps (`content_gap`, `authority_gap`, `entity_gap`, `citation_gap`) (`?toolsets=ai_visibility`)
- `get_crawler_logs` - Inspect AI crawler activity (GPTBot, OAI-SearchBot, PerplexityBot, ClaudeBot) (`?toolsets=ai_visibility`)
- `answers_questions` - Read real unanswered visitor questions captured by Frase Answers (`?toolsets=ai_visibility`)

### Traffic & Analytics (`grow` default + `?toolsets=search_console`)
- `traffic` - Site traffic by `action`: `gsc_overview`, `gsc_queries` (supports `min_position` and `max_position`), `gsc_pages`, `ga4_overview`, `ga4_pages`, `ai_referrals`, `bing_overview`, `bing_queries`, `bing_pages`, and `connect_link` (`grow`)
- `get_metric_series` - Time-series trend data for traffic and AI visibility (hosted, `grow`)
- `list_performance_alerts` - List search performance alerts and lost AI citations, with optional `site_id` filtering (`grow`)
- `get_content_gaps` / `resolve_alert` - Find content gap queries and resolve alerts (`?toolsets=search_console`)

### Audits & Site Health (`?toolsets=audits`)
- `list_audits` - List site audits
- `start_audit` - Start a site audit (`full`, `technical`, `content`, `quick`, or `section`)
- `get_audit` - Get audit details with pages and prioritized issues
- `export_audit` - Export audit data as JSON or CSV
- `audit_page` - Audit a single URL for E-E-A-T, GEO, and SEO scores
- `audit_repeats` / `get_audit_resolution` - Manage recurring audits and check fix verification (hosted)
- `get_site_health` / `get_cannibalization` / `get_link_graph` - Inspect site health, keyword cannibalization, and internal link structure

### Optimizations & Monitoring (`?toolsets=improve`)
- `list_optimizations` / `start_optimization` / `get_optimization` - List, start, and inspect optimization sessions
- `resolve_optimization` - Apply one suggestion (`apply`) or dismiss a session (`dismiss`)
- `get_optimization_insights` - Review optimization impact across content
- `republish_content` - Republish optimized content to its connected CMS
- `toggle_content_monitoring` / `get_monitoring_status` / `get_auto_optimization_status` / `toggle_auto_optimization` - Manage decay monitoring and auto-optimization
- `generate_hero_image` - Generate and attach an AI hero image to an existing article

### Competitors, Clusters & Backlinks (`?toolsets=competitors`)
- `competitive_analysis` / `start_competitive_analysis` / `generate_brief_from_analysis` / `delete_competitive_analysis` - Run and act on competitive page analyses
- `search_locations` - Look up `location_name` (for `start_competitive_analysis`) and `location_code` (for `start_research`) values for regional SERP analysis
- `topic_cluster` / `write_cluster` - Manage topic clusters and pillar assignments
- `backlinks` - Inspect backlink profile and prospects (hosted)

### Governance Rules, Playbooks, Templates, Atomization & Webhooks (`?toolsets=rules,automation`)
- `rule_set` / `write_rule` / `change_rule` - Manage content governance rules (`?toolsets=rules`)
- `content_playbook` / `playbook_run` - Inspect existing playbooks (`list`, `get`, `run_status`) and start or resume runs (`?toolsets=automation`)
- `content_template` / `create_template` / `extract_template` - Manage reusable outline templates (`?toolsets=automation`)
- `create_atomization` / `get_atomization` / `batch_atomize` / `export_atomization` - Repurpose winning articles into LinkedIn, X, newsletter, and Instagram formats (`?toolsets=automation`)
- `list_webhooks` / `write_webhook` (hosted) / `get_webhook` (hosted) / `delete_webhook` (hosted) - Manage webhook subscriptions (`?toolsets=automation`)

### Redirects (`?toolsets=site_setup`, hosted only in `tools/list`)
- `list_redirects` - List a site's redirects (`from`, `to`, `status`, `active`), or pass `chains: true` to find multi-hop chains and loops
- `write_redirect` - Create, update, or delete a FraseCMS redirect (live site updates immediately; confirm with the user first)

## Agent Skills

Install the 12 Frase agent skills so your assistant follows Frase's safety gates, toolset routing, and SEO/AEO/GEO/CRO playbooks automatically:

```bash
npx skills add frase-io/mcp-server
```

## MCP Resources

Browse Frase data directly via MCP resources:

- `frase://sites` - List all your sites
- `frase://sites/{id}` - View individual site details
- `frase://content` - List all content items
- `frase://content/{id}` - View content with full body
- `frase://briefs` - List all briefs
- `frase://briefs/{id}` - View brief with outline

## MCP Prompts

Pre-built workflows for common growth tasks:

| Prompt | Description |
|--------|-------------|
| `create_seo_article` | Full workflow: research, brief, outline, content generation |
| `optimize_content` | Analyze content and apply optimization suggestions |
| `keyword_research` | Research keywords, SERP analysis, and content opportunities |
| `competitor_analysis` | Analyze competitor content and find gaps |
| `content_audit` | Run site audit and prioritize improvements |
| `content_pipeline` | Full content lifecycle: research, brief, write, optimize, publish, monitor |
| `content_watchdog` | Monitor performance, fix ranking drops, re-optimize underperforming content |

## Configuration

| Variable | Required | Description |
|----------|----------|-------------|
| `FRASE_API_KEY` | Only for stdio/CI (not needed for hosted OAuth or `frase login`) | Your Frase API key from [next.frase.io/settings/api-keys](https://next.frase.io/settings/api-keys) |
| `FRASE_MCP_TOOLSETS` | No | Comma-separated tool groups to list on stdio (default: `basics,grow`). Valid groups: `basics`, `grow`, `improve`, `search_console`, `audits`, `competitors`, `ai_visibility`, `rules`, `library`, `site_setup`, `automation`, or `all`. On hosted HTTP use `?toolsets=<groups>` or `X-MCP-Toolsets`. |
| `FRASE_API_URL` | No | Override API URL (default: `https://next.frase.io/api/v1`) |

## Troubleshooting

### Tool not listed in your client

If a skill or workflow names a tool your client does not see in `tools/list`, enable its toolset group (for example `https://next.frase.io/api/mcp?toolsets=grow,audits,improve` on hosted HTTP or `FRASE_MCP_TOOLSETS=grow,audits,improve` on stdio), or use the default-listed alternative documented in the skill.

### Server not appearing in Claude Desktop

1. Verify your config file location:
   - **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
   - **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
2. Validate JSON syntax.
3. Quit and reopen Claude Desktop completely.

### Server not working in Claude Code

1. Verify the server is registered: `claude mcp list`
2. Check server status: `claude mcp status frase`
3. Remove and re-add if needed: `claude mcp remove frase`

### Authentication errors

- Verify your API key at [next.frase.io/settings/api-keys](https://next.frase.io/settings/api-keys) (or re-run browser OAuth on the hosted server).
- Ensure the key has not expired and has the required permissions/scopes.

### Rate limiting

The server retries short per-minute bursts with exponential backoff. Three limits apply independently: a per-minute burst (`rate_limit_exceeded`, retry shortly), a sustained hourly ceiling (`hourly_limit_exceeded`, wait for `Retry-After`), and a monthly request budget (`monthly_budget_exceeded`, upgrade or wait for the next cycle).

## Support

- [Frase Documentation](https://docs.frase.io)
- [API Documentation](https://next.frase.io/api/docs)
- [GitHub Issues](https://github.com/frase-io/mcp-server/issues)
- Email: [support@frase.io](mailto:support@frase.io)

## Privacy Policy

**[Frase Privacy Policy](https://www.frase.io/company/privacy)**

This server connects to your Frase account and sends the requests you make to the Frase API. It collects no data of its own beyond the tool-invocation telemetry described below, and it does not read your conversation history, files, or memory.

- **What is collected:** for each tool call: your Frase organization ID and user ID (or API key ID), the tool name, a SHA-256 hash of the arguments (not the arguments themselves), the argument size in bytes, how long the call took, whether it succeeded, an error type if it failed, and a timestamp. This is used for auditing and reliability.
- **What is not collected:** conversation content, prompts, or any argument values in readable form.
- **Storage and retention:** telemetry is stored against your Frase organization and retained per the retention terms in the privacy policy above.
- **Third-party sharing:** none beyond the subprocessors named in the privacy policy.
- **Deletion:** email [support@frase.io](mailto:support@frase.io) to request deletion of your data.

## License

MIT
