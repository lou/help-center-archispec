---
sidebar_position: 2
title: Usage
---

# Use Archispec from chat

After [connecting](/mcp/connexion), talk to ChatGPT or Claude as usual. The assistant calls Archispec when relevant.

## Example prompts

- “List my Archispec projects”
- “Import this product: [supplier URL] into project X, living room area”
- “Create this armchair in two areas: Living room × 2, Bedroom × 1”
- “Import this product CSV into project Y” (after mapping columns)

## What is possible

| Action | Detail |
|--------|--------|
| Browse | Projects, products, areas, lots, tasks, work items, validations, purchases |
| Create a product | Project or company library, area × quantity placements, lot, supplier, images |
| Spreadsheet import | Up to 50 rows per batch; the assistant maps columns to the Archispec model |
| Extract a URL | When the supplier page is reachable; otherwise complete fields in chat |

Creates are logged in product history with source **AI assistant**.

## Confirmation before create

By default the assistant can show a recap before saving. You approve in chat, then it confirms the create.

You can ask to skip confirmation next time (MCP preference) — and turn it back on later.

## Images

The assistant sends supplier image URLs first. If the site blocks server download, it can resend the photo from chat (file). Always prefer the highest resolution available.

Some sites (Cloudflare, bot protection) block automatic HTML extraction: title and price may then be completed in the conversation.

## Project / area / lot choices

When the assistant offers a project or area, labels are plain options to select — not links that open Archispec. Useful links appear after create (open the product sheet).

## Limits

- Batch import: **50 products** max per call (several batches in a row are fine)
- The assistant is limited to your Archispec account permissions
- No bypass of supplier anti-bot protections

## Go further

- Product page: [archispec.fr/en/mcp](https://archispec.fr/en/mcp)
- [Connect ChatGPT / Claude](/mcp/connexion)
