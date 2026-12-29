---
name: frase-atomization
description: "Turn proven high-performing Frase articles into channel-native LinkedIn carousels, Twitter/X threads, newsletters, and Instagram carousels: winner selection via traffic data, brand voice grounding, overwrite safety confirmation, and editorial polish. Works via MCP or CLI."
---

# Frase Content Atomization: Winner-First, Channel-Native Distribution

This skill teaches you how to pick **proven high-performing articles** (not random drafts), repurpose them into channel-native social and newsletter formats with Frase atomization, and polish the output so it earns zero-click engagement without AI clichés.

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`).

## Tool Availability

- **Requires `?toolsets=automation` (or `FRASE_MCP_TOOLSETS=basics,grow,automation`), NOT in default `basics,grow`:** `create_atomization`, `get_atomization`, `batch_atomize`, `export_atomization`.
- **Default (`basics` + `grow`, always listed):** `list_sites`, `traffic` (`gsc_pages`, `ga4_pages`, `ai_referrals`), `brand` (`context`, `terminology`), `list_content`, `get_content`, `get_usage`.
- **Fallback rule:** Standard MCP clients validate calls against `tools/list`. If `create_atomization` or `batch_atomize` is not listed in your session, ask the user to connect with `?toolsets=automation` (for example `https://next.frase.io/api/mcp?toolsets=grow,automation` or `FRASE_MCP_TOOLSETS=basics,grow,automation`) rather than guessing or failing silently.

## Prerequisites

- Frase MCP server connected with `?toolsets=automation` OR `frase` CLI installed (`npx @frase/cli`).
- For stdio/CLI: `FRASE_API_KEY` set (from https://next.frase.io/settings/api-keys) or signed in via `frase login`.
- Target `site_id` confirmed via `list_sites`.

## Supported Formats

| Type | Channel Format |
|------|----------------|
| `linkedin_carousel` | LinkedIn carousel |
| `twitter_thread` | Twitter/X thread |
| `newsletter` | Email newsletter |
| `instagram_carousel` | Instagram carousel |

**Overwrite safety rule:** One atomization exists per format per article. Generating a format that already exists **overwrites the previous result permanently**. Always check for an existing atomization first and confirm with the user before overwriting it.

## Workflow

### Step 1: Select Proven Winners (Never Pick Randomly From `list_content`)

Amplify content that already proves commercial demand or reader resonance:

**Via MCP (default `grow`):**
```
1. Call `traffic` with `site_id` across revenue and intent signals:
   - `action: "ga4_pages"` sorted by `key_events` or `engaged_sessions` (articles already driving conversions)
   - `action: "ai_referrals"` (articles already earning high-intent visits from AI assistants)
   - `action: "gsc_pages"` sorted by `clicks` (proven organic winners)
2. Map the top-performing URLs to their `content_id` via `list_content`, and read the winning piece via `get_content` to verify concrete numbers, frameworks, and customer proof worth highlighting.
3. Load brand voice and terminology rules via `brand` (`action: "context"`, `site_id`) before reviewing derived copy, then check the drafted social/newsletter text via `brand` (`action: "terminology"`, `text`, `site_id`).
```

### Step 2: Check Existing Atomizations Before Generating (Overwrite Safety)

Before calling `create_atomization` or `batch_atomize`:
1. Check whether the article already has a saved atomization for the requested format (via `get_atomization` if an ID is known, or ask the user / inspect prior runs).
2. If an atomization of that type already exists, **tell the user it will be overwritten and wait for explicit confirmation** before regenerating.

### Step 3: Generate One Format or a Multi-Channel Batch (`?toolsets=automation`)

**Single format (MCP):**
```
1. Call `create_atomization` with `content_id` (required) and `type` (`linkedin_carousel`, `twitter_thread`, `newsletter`, or `instagram_carousel`).
2. Poll `get_atomization` with the returned atomization ID until generation completes.
```

**Multiple formats for one article (MCP):**
```
1. Call `batch_atomize` with `content_id` and `types` (1 to 4 formats).
2. Note: `batch_atomize` returns one atomization ID per format (there is no batch job ID).
3. Poll `get_atomization` for each returned ID until ready.
```

**Via CLI:**
```bash
frase atomize start <content-id> --type linkedin_carousel
frase atomize batch --content-id <content-id> --types linkedin_carousel twitter_thread newsletter
frase atomize get <atomization-id>
```

### Step 4: Enforce Channel-Native Editorial Craft (Anti-Slop Review)

Never hand raw generated copy straight to the user without editing it against `brand` (`context` / `terminology`) and channel craft:

- **Hard bans:** Zero generic AI throat-clearing ("In today's fast-paced landscape...", "Let's dive in", "Game-changing"), zero fabricated metrics or quotes, and zero lazy "click my link to learn anything" teasers.
- **LinkedIn carousel (`linkedin_carousel`):**
  - Slide 1 must deliver a concrete pattern-interrupt hook (specific buyer pain, counterintuitive benchmark, or real cost of inaction from the source article).
  - One sharp idea per slide, skimmable in 3 seconds, delivering complete zero-click value before the closing CTA.
- **Twitter/X thread (`twitter_thread`):**
  - Open with a tight, claim-plus-evidence tweet (no "A thread 1/9" filler).
  - Keep every subsequent post self-contained with concrete data, tradeoffs, or tactical steps from the article.
- **Newsletter (`newsletter`):**
  - Lead with a clear editorial point of view tied to a buyer decision, include one concrete example or comparison, and close with one focused CTA.
- **Instagram carousel (`instagram_carousel`):**
  - Short, high-contrast headlines per slide built for mobile scanning.

### Step 5: Export for Distribution (`?toolsets=automation`)

**Via MCP:**
```
1. Call `export_atomization` with `id` and `format`: `"markdown"`, `"text"`, or `"json"` (default).
2. Suggest a staggered multi-day distribution cadence rather than posting every channel at once.
```

**Via CLI:**
```bash
frase atomize export <atomization-id> --format markdown
frase atomize export <atomization-id> --format text
```

## Compounding Loop Handoffs

- **Upstream:** Proven winners identified in `frase-site-briefing` (`traffic` `ga4_pages` / `ai_referrals` / `gsc_pages`) or freshly launched flagship pieces from `frase-content-pipeline` / `frase-studio`.
- **Downstream:** Track downstream referral and branded search lift in `frase-dashboards` and `frase-site-briefing`.
