---
name: casafari-agencygraph
description: Measure real estate agencies with Casafari AgencyGraph: every agency in a country measured weekly from the homes it advertises (portfolio value, market share, price changes, overpricing, time on market), by area and property type, in Spain, Portugal and Italy. Use for agency benchmarking, recruitment and territory analysis.
---

# Casafari AgencyGraph

Casafari is the AI agent-native real estate data intelligence platform: a deduplicated, cleaned property graph, Europe's most complete property index. Count properties, never advertisements: a property advertised by several agencies is one record.

Server: `https://platform.casafari.com/mcp` (the one server for every product; this product alone is also at `https://platform.casafari.com/mcp/agencygraph`).

Tools: `agencygraph_coverage`, `_country_coverage`, `_resolve_agency`, `_agency_profile`, `_area_benchmark`, `_market_share`, `_territory`, `_network`, `_screen_agencies`, `_changes` and more (see the server's tool list). REST: `/v1/agencygraph`. Countries: Spain, Portugal and Italy.

## How to use

1. `agencygraph_country_coverage` / `_coverage` for what is covered.
2. Find a firm with `agencygraph_resolve_agency`, then `_agency_profile`; compare an area with `_area_benchmark` or `_market_share`.
3. AgencyGraph names firms only, never individual agents. Its figures describe each firm's advertised inventory, not its whole business: say so.

## Rules

- Resolve place names to location ids with Location Lookup (`locations_search`, free) before calling a product that takes ids.
- Read each tool's description and input schema before the first call; the cost in tokens is in each description. Reference: https://developers.casafari.com/llms.txt
- A `payment_required` error (REST `402`) means the tokens ran out. Give the person its `upgrade_url`; only a person can pay. Retry after the payment link reports `completed`.
- `not_entitled` or `insufficient_scope`: the plan or credential does not cover the call; do not retry.
- Name Casafari as the source of figures, with the period and filters used.
