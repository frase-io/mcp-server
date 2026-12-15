---
name: frase-atomization
description: "Turn one article into derived formats (LinkedIn carousel, Twitter/X thread, newsletter, Instagram carousel) using Frase: create, batch, review and export. Works via MCP or CLI."
---

# Frase Content Atomization

This skill teaches you how to turn one article into derived formats using Frase: a LinkedIn carousel, a Twitter/X thread, a newsletter and an Instagram carousel.

**Works with:** Frase MCP server (`@frase/mcp-server`) OR Frase CLI (`@frase/cli`)

## Prerequisites

- Frase MCP server connected OR `frase` CLI installed (`npx @frase/cli`)
- `FRASE_API_KEY` environment variable set (get from https://next.frase.io/settings/api-keys), or run `frase login` once
- An article to repurpose (use `list_content` / `frase content list`)

## What is Content Atomization?

Atomization generates a derived format from an article, without writing from scratch. There are four formats:

| Type | Output |
|------|--------|
| `linkedin_carousel` | LinkedIn carousel |
| `twitter_thread` | Twitter/X thread |
| `newsletter` | Newsletter |
| `instagram_carousel` | Instagram carousel |

One atomization is one format for one article. Generating a format again replaces the earlier result of that type. Completion can notify your configured webhooks.

## Workflow

### Step 1: Select Content to Atomize

**Via MCP:**
```
1. Use `list_content` to find the article
2. Choose high-performing or evergreen pieces, they repurpose best
3. Note the content_id
```

**Via CLI:**
```bash
frase content list --site-id <id>
```

### Step 2: Generate One Format

**Via MCP:**
```
1. Use `create_atomization` with:
   - content_id: the article (required)
   - type: one of linkedin_carousel, twitter_thread, newsletter, instagram_carousel (required)
2. It returns an atomization ID. Poll `get_atomization` with that ID until it is no longer generating
```

**Via CLI:**
```bash
frase atomize start <content-id> --type twitter_thread
frase atomize get <atomization-id>      # poll until ready
```

### Step 3: Review the Result

**Via MCP:**
```
1. Use `get_atomization` with the atomization ID
2. It returns the format's status, content and assets
```

**Via CLI:**
```bash
frase atomize get <atomization-id>
frase atomize get <atomization-id> --json   # full details
```

### Step 4: Export

**Via MCP:**
```
1. Use `export_atomization` with:
   - id: the atomization ID
   - format: json (default), text or markdown
```

**Via CLI:**
```bash
frase atomize export <atomization-id> --format markdown
frase atomize export <atomization-id> --format text
```

### Step 5: Generate Several Formats for One Article

**Via MCP:**
```
1. Use `batch_atomize` with:
   - content_id: the article
   - types: 1 to 4 of the formats above
2. It returns one atomization ID per format (there is no batch job ID)
3. Check each result with `get_atomization`
```

**Via CLI:**
```bash
frase atomize batch --content-id <id> --types linkedin_carousel twitter_thread newsletter
```

To repurpose several articles, run one batch per article.

## Key Principles

1. **Atomize high performers first**: articles with proven engagement repurpose best
2. **Match the format to the channel**: carousels for LinkedIn and Instagram, threads for Twitter/X, newsletter for email
3. **Review before posting**: read the generated copy and edit it for your voice
4. **Don't post everything at once**: spread posts across days or weeks
5. **Track which formats perform**: keep the ones that work for each channel
