---
name: frase-playbook-automation
description: "Automate multi-step content workflows using Frase playbooks, templates, and content rules with tiered autonomy, upfront usage checks before uncancellable runs, and strict rule-gated publish safety. Works via MCP or CLI."
---

# Frase Playbook Automation: Tiered Autonomy & Governance Gates

This skill teaches you how to combine Frase **content rules**, **templates**, and **playbooks** to scale content production safely without burning uncancellable credits or publishing unreviewed slop.

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`).

## Tool Availability

- **Requires `?toolsets=automation` (or `FRASE_MCP_TOOLSETS=basics,grow,automation`), NOT in default `basics,grow`:** `content_playbook`, `playbook_run`, `content_template`, `create_template`, `extract_template`, `list_webhooks`, plus hosted-only `write_webhook`, `get_webhook`, `delete_webhook`.
- **Requires `?toolsets=rules` (or `FRASE_MCP_TOOLSETS=basics,grow,rules`), NOT in default `basics,grow`:** `rule_set`, `write_rule`, `change_rule`.
- **Default (`basics` + `grow`, always listed):** `list_sites`, `get_usage`, `evaluate_rules`, `update_brief`, `publish_content`, `write_cms_post`, `bulk_cms_posts`.
- **Fallback rule:** Standard MCP clients validate calls against `tools/list`. If `content_playbook`, `playbook_run`, or `rule_set` is not listed in your session, ask the user to connect with `?toolsets=automation,rules` (for example `https://next.frase.io/api/mcp?toolsets=grow,automation,rules` or `FRASE_MCP_TOOLSETS=basics,grow,automation,rules`) rather than guessing or failing silently. Standalone `evaluate_rules` is always available in default `grow`.

## Prerequisites

- Frase MCP server connected with `?toolsets=automation,rules` OR `frase` CLI installed (`npx @frase/cli`).
- For stdio/CLI: `FRASE_API_KEY` set (from https://next.frase.io/settings/api-keys) or signed in via `frase login`.
- Target `site_id` confirmed via `list_sites`.

## Tiered Autonomy Model (How 0.1% Teams Scale Without Shipping Slop)

Never turn on blind end-to-end auto-publishing across an entire site. Operate in three deliberate tiers:

1. **Tier 1 (Default: Draft-First):** Every new playbook or template workflow ends in a draft (`status: "draft"`) or a `human_review` pause plus `evaluate_rules`. Humans verify hook, proof, and positioning before anything goes live.
2. **Tier 2 (Earned Rule-Gated Automation):** Graduate specific repeatable workflows (for example structured freshness updates on proven pages) to tighter automation only after multiple consecutive clean runs backed by strict error-severity `rule_check` gates.
3. **Tier 3 (Permanently Human-Approved):** Pricing pages, legal/compliance statements, competitor comparisons, customer claims, and core product landing pages **permanently** keep a `human_review` step and explicit human publish approval.

## Core Concepts

- **Playbooks:** Multi-step workflow chains (for example research -> brief -> `human_review` -> generate -> `rule_check`) passing outputs via `{{outputs.briefId}}` and `{{outputs.contentId}}`. Playbook runs may create research, briefs, articles, images, or optimizations and consume plan allowance.
- **Templates:** Structured brief blueprints (sections, boilerplate, word targets, field defaults) extracted from proven winners (`extract_template`).
- **Content Rules & Rule Sets:** Up to 3 enabled rule sets at once, enforcing 9 condition types (`score_threshold`, `term_compliance`, `verify_chips`, `word_count`, `meta_required`, `link_count`, `section_required`, `regex_pattern`, `competitor_filter`). Error-severity failures block publishing across every surface (`422 rules_blocked`).

## Workflow

### Step 1: Configure Content Rules (`?toolsets=rules`)

**Via MCP:**
```
1. Call `rule_set` (`action: "list"`) to inspect existing rule sets, and `rule_set` (`action: "get"`, `rule_set_id`) to inspect individual rules.
2. Create or update rules with `write_rule` (`action: "create_set"`, `"create"`) and `change_rule`.
   - `score_threshold`: e.g. `{"scoreType":"seo","operator":">=","threshold":70}` (or `geo` / `eeat`)
   - `term_compliance`: enforces Brand Hub never/avoid terms
   - `verify_chips`: caps unverified-claim markers
   - `word_count`, `meta_required`, `link_count`, `section_required`, `competitor_filter`
   - `regex_pattern`: matches stored text as-is (Markdown patterns like `^#` do not match stored CMS post HTML)
```

**Via CLI:**
```bash
frase rules list
frase rules set create "Commercial Quality Gate"
frase rules create --name "GEO >= 70" --condition-type score_threshold --config '{"scoreType":"geo","operator":">=","threshold":70}'
frase rules set add-rule --set-id <set-id> --rule-id <rule-id>
```

### Step 2: Inspect, Extract, and Preview Templates (`?toolsets=automation`)

Extract templates from **proven revenue/conversion winners** rather than inventing abstract outlines:

**Via MCP:**
```
1. Call `content_template` (`action: "list"`) to inspect existing templates.
2. Call `content_template` (`action: "apply"`, `template_id`, optional `brief_id`) to preview the resolved outline and boilerplate without mutating anything; passing `brief_id` returns a `preview_token`.
3. Attach the previewed template to a brief with `update_brief` (`template_id`, `preview_token`, optional `replace_outline`). (`create_brief` itself does not take a template.)
4. Or call `extract_template` from a high-performing brief or article to turn its winning structure into a reusable template.
```

**Via CLI:**
```bash
frase template list
frase template get <template-id>
frase template extract --brief-id <brief-id>
```

### Step 3: Inspect Existing Playbooks (`?toolsets=automation`, Read-Only)

`content_playbook` is **read-only** (`list`, `get`, `run_status`). New playbooks and step definitions are created or edited in the Frase web app.

**Via MCP:**
```
1. Call `content_playbook` (`action: "list"`) to see available playbooks.
2. Call `content_playbook` (`action: "get"`, `playbook_id`) to inspect every step before running:
   - `tool` steps (research, brief, generate, optimize)
   - `rule_check` steps (evaluates against a rule set or all enabled sets)
   - `human_review` steps (pauses for explicit human approval)
   - `onFail` behavior (`retry_previous` up to `maxRetries`, `stop`, or `continue`)
```

**Via CLI:**
```bash
frase playbook list
frase playbook get <playbook-id>
```

### Step 4: Check Usage, Confirm Scope, Then Run Playbook (`?toolsets=automation`)

**Ironclad cost & safety gate:** Starting a playbook run spends credits/article allowance and **cannot be cancelled via MCP** (cancellation is CLI-only via `frase playbook cancel`).

1. **Always call `get_usage` first** to inspect remaining credits, articles, and research allowance.
2. Show the user: playbook name, every step it will execute (from `content_playbook` `action: "get"`), target `topic` or `content_id`, and expected allowance impact.
3. Wait for **explicit user confirmation** before calling `playbook_run` (`action: "start"`).
4. Only after confirmation:
```
- Call `playbook_run` with `action: "start"`, `playbook_id`, and `topic` + `site_id` (required for brief-creating playbooks without `content_id`) or `content_id`.
- Poll `content_playbook` with `action: "run_status"` (`playbook_id`, `run_id`) to track each step.
- When a `human_review` step pauses, present the generated artifact, scores, and rule results to the user, and call `playbook_run` (`action: "resume"`, `playbook_id`, `run_id`, `input`) only with their explicit decision.
```

**Via CLI:**
```bash
frase playbook run <playbook-id> --topic "keyword research tools"
frase playbook status <run-id> --playbook-id <playbook-id> --compact
frase playbook input <run-id> --playbook-id <playbook-id> --approved
frase playbook cancel <run-id> --playbook-id <playbook-id>   # CLI-only cancellation
```

### Step 5: Standalone Rule Gate & Safe Publishing (Default `grow`)

```
1. Call `evaluate_rules` with `content_id` (or `post_id` or raw text + `site_id`; omit `rule_set_id` to evaluate all enabled sets).
2. Fix every error-severity failure (`rules_blocked`) before proposing publish.
3. Before publishing any resulting article, CMS post, or FraseCMS page:
   - **Step A (Read-only preview BEFORE asking):**
     - Articles: call `publish_content` with `preview: true` (dry run).
     - FraseCMS posts: call `cms_post` (`action: "get"` or `"preview"`) plus `evaluate_rules` (`bulk_cms_posts` with `action: "publish"` is NOT a preview and immediately publishes any unheld post on the first call).
     - FraseCMS pages: call `studio_page` with `action: "preview"` and `action: "review"`.
   - **Step B (Explicit human consent):** Show the user scores, preview link, planned URL, and all rule warnings, and wait for an explicit human **"yes"** in the conversation.
   - **Step C (Publish ONLY after explicit "yes"):** Call `publish_content` (without `preview: true`), `bulk_cms_posts` (`action: "publish"`, handling any `review_required` -> `approval_codes` follow-up for held posts), or `studio_publish` with `confirmed: true` (and `preview_facts` when returned).
   - **Ban silent `force: true`:** Never pass `force: true` on `publish_content`, `bulk_cms_posts`, or `studio_publish` unless you showed every warning-level rule violation and the user explicitly approved overriding them. (`force: true` never bypasses `review_required` / `approval_codes` on `bulk_cms_posts`.)
```

## Compounding Loop Handoffs

- **Upstream:** Winning page structures from `frase-content-pipeline` / `frase-site-briefing` (`extract_template`) and brand standards from `brand`.
- **Downstream:** Safe publishing in `frase-cms-publishing` and ongoing quality/decay verification in `frase-content-optimization` / `frase-ai-visibility`.
