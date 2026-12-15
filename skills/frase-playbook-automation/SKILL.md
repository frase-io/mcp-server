---
name: frase-playbook-automation
description: Automate multi-step content workflows using Frase playbooks, templates, and content rules to chain research to publish with quality gates. Works via MCP or CLI.
---

# Frase Playbook Automation

This skill teaches you how to automate content workflows using Frase's playbooks, templates, and content rules, chaining multi-step operations with quality gates and human review points.

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`)

## Prerequisites

- Frase MCP server connected OR `frase` CLI installed (`npx @frase/cli`)
- `FRASE_API_KEY` environment variable set (get from https://next.frase.io/settings/api-keys), or run `frase login` once
- A Frase site with content (check: `list_sites` / `frase sites list`)

## Concepts

### Playbooks
Multi-step workflow chains, for example research → brief → generate → human review → rule check. Steps run sequentially, passing outputs between them via `{{outputs.briefId}}`. A playbook run may create research, briefs, articles, images or optimizations and auto-apply content changes.

### Templates
Structured blueprints for briefs: section definitions, boilerplate blocks, field defaults, word count targets. Ensure consistent content structure across articles.

### Content Rules
Quality gates with 9 condition types: score thresholds (SEO/GEO), term compliance (brand terminology), word count, meta tags, link counts, section requirements, regex patterns, competitor mention filters, and verify chip limits.

### Rule Sets
Groups of rules applied together. The app allows at most 3 enabled rule sets at a time. Evaluate content against all rules in a set before publishing.

## Workflow

### Step 1: Set Up Content Rules

Define quality standards your content must meet before publishing.

**Via MCP:**
```
1. Use `rule_set` with action `list` to see existing rule sets
2. Use `rule_set` with action `get` and `rule_set_id` to inspect a specific rule set's rules and configuration
3. Use `evaluate_rules` to check content against a rule set
4. Rule sets and rules can be created via MCP (`write_rule` with action `create_set`, `write_rule` with action `create`), the CLI, or the Frase UI
5. Rule types (condition_type values):
   - score_threshold: minimum SEO/GEO/EEAT score (config: {"scoreType":"seo","operator":">=","threshold":70})
   - term_compliance: brand terminology (never/avoid terms)
   - verify_chips: cap unverified-claim markers
   - word_count: min/max word count
   - meta_required: require title, description, etc.
   - link_count: min internal/external links
   - section_required: required headings
   - regex_pattern: custom pattern matching (matches the stored text, so markdown patterns like `^#` do not match a CMS post's HTML)
   - competitor_filter: block competitor brand mentions
```

**Via CLI:**
```bash
frase rules list
frase rules set create "Blog Quality Standards"
frase rules create --name "SEO >= 70" --condition-type score_threshold --config '{"scoreType":"seo","operator":">=","threshold":70}'
frase rules set add-rule --set-id <set-id> --rule-id <rule-id>
```

### Step 2: Create or Choose a Template

Templates ensure consistent content structure.

**Via MCP:**
```
1. Use `content_template` with action `list` to see available templates
2. Use `content_template` with action `apply` and `template_id` to read a template's resolved outline, field defaults and boilerplate. It changes nothing. Add `brief_id` to see what applying would change; that returns a `preview_token`
   To attach it, call `update_brief` with `template_id`, that `preview_token` and, to swap the outline, `replace_outline`. (`create_brief` itself takes no template)
3. Or use `extract_template` from an existing high-performing brief to reuse its structure
```

**Via CLI:**
```bash
frase template list
frase template get <template-id>
frase template extract --brief-id <brief-id>   # create template from existing brief
```

### Step 3: Create a Playbook

Chain multiple steps into an automated workflow.

**Via MCP:**
```
1. Use `content_playbook` with action `list` to see existing playbooks
2. Use `content_playbook` with action `get` and `playbook_id` to review a playbook's steps
3. A playbook step is one of three types:
   - tool: runs a Frase tool (for example research, create a brief, generate content, optimize)
   - rule_check: evaluates the content against a rule set (or every enabled set)
   - human_review: pauses for human approval
4. Steps chain via output references: {{outputs.briefId}}, {{outputs.contentId}}
```

**Via CLI:**
```bash
frase playbook list
frase playbook get <playbook-id>
```

### Step 4: Run the Playbook

**Via MCP:**
```
1. Use `playbook_run` with action `start` and:
   - playbook_id: the playbook to execute
   - topic: the target keyword or topic (optional)
   - content_id: existing content ID to run against, e.g. for optimization playbooks (optional)
2. Poll `content_playbook` with action `run_status` (with `playbook_id` and `run_id`) for progress
3. Each step completes before the next begins
4. Human review steps pause until approved
5. If a step fails, its onFail setting decides what happens:
   - "retry_previous": go back and retry the previous step (up to maxRetries; not allowed on the first step)
   - "stop": halt the playbook
   - "continue": carry on to the next step
```

**Via CLI:**
```bash
frase playbook run <playbook-id> --topic "keyword research tools"
frase playbook status <run-id> --playbook-id <playbook-id>             # poll progress
frase playbook status <run-id> --playbook-id <playbook-id> --compact   # short status for polling
```

### Step 5: Monitor and Iterate

**Via MCP:**
```
1. Use `content_playbook` with action `run_status` (with `playbook_id` and `run_id`) to check each step's outcome
2. Review any rule failures; they indicate content quality issues
3. Use `playbook_run` with action `resume` (with `playbook_id`, `run_id` and `input`) to respond to human review steps or provide required input
4. Note: Cancelling runs is available via CLI (`frase playbook cancel`) but not via MCP
```

**Via CLI:**
```bash
frase playbook status <run-id> --playbook-id <playbook-id>
frase playbook input <run-id> --playbook-id <playbook-id> --approved   # answer a human review step
frase playbook cancel <run-id> --playbook-id <playbook-id>
```

### Step 6: Evaluate Content Against Rules (Standalone)

You can evaluate any content against rules without running a full playbook:

**Via MCP:**
```
1. Use `evaluate_rules` with content_id (rule_set_id optional: omit to evaluate
   every enabled set; post_id and raw text are also accepted)
2. Review pass/fail per rule: a "fail" means publishing would refuse (rules_blocked)
3. Fix error-severity failures before publishing; warning-only refusals accept
   force (force: true on publish_content / write_cms_post, --force on the CLI)
```

**Via CLI:**
```bash
frase rules evaluate --content-id <id>          # --set-id optional
frase rules evaluate --post <post-id>
frase rules evaluate --file draft.html --site-id <site-id>
```

## Example Playbook Flow

```
Research → Brief → Review brief (human) → Generate → Quality check (rule_check)
                                                          │
                       on failure, onFail "retry_previous" goes back one step (up to maxRetries)
```

## Key Principles

1. **Rules before publishing**: the platform enforces this server-side: every publish surface (editor, API, MCP, CLI, scheduled) refuses error-severity rule failures with `rules_blocked`. Playbook `rule_check` steps evaluate mid-pipeline; warnings pass a step unless its "When a warning fires" setting is "Stop the run"
2. **Templates for consistency**: reuse templates across similar content types
3. **Extract from winners**: create templates from your best-performing content
4. **Human review for high-stakes**: add review gates for commercial and legal content
5. **Start simple**: begin with 3-4 step playbooks, add complexity as needed
6. **Monitor run failures**: failed steps reveal process issues to fix
