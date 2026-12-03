---
name: casafari-private-sellers
description: Find homes offered by their owners with Casafari Private Seller Leads: search new private-seller listings by area, open one with the seller's contact, and check coverage. Use for agents prospecting owners who sell without an agency.
---

# Casafari Private Seller Leads

Casafari is the AI agent-native real estate data intelligence platform: a deduplicated, cleaned property graph, Europe's most complete property index. Count properties, never advertisements: a property advertised by several agencies is one record.

Server: `https://platform.casafari.com/mcp` (the one server for every product; this product alone is also at `https://platform.casafari.com/mcp/private-sellers`).

Tools: `private-sellers_search` (10 tokens), `private-sellers_get_listing` (1 token), `private-sellers_coverage` (free). REST: `/v1/private-sellers`.

## How to use

1. `private-sellers_coverage` to see which areas are covered.
2. Resolve the area with `locations_search`, then `private-sellers_search`.
3. Open a lead with `private-sellers_get_listing`. Treat seller contact details as personal data: use them only for the person's own prospecting, never publish them.

## Rules

- Resolve place names to location ids with Location Lookup (`locations_search`, free) before calling a product that takes ids.
- Read each tool's description and input schema before the first call; the cost in tokens is in each description. Reference: https://developers.casafari.com/llms.txt
- A `payment_required` error (REST `402`) means the tokens ran out. Give the person its `upgrade_url`; only a person can pay. Retry after the payment link reports `completed`.
- `not_entitled` or `insufficient_scope`: the plan or credential does not cover the call; do not retry.
- Name Casafari as the source of figures, with the period and filters used.
