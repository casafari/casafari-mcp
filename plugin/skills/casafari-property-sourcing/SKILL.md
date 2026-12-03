---
name: casafari-property-sourcing
description: Find homes for sale or rent with Casafari Property Sourcing: search and count properties by area, price, size and features, open a property with its agencies and price history, get closing prices where known, and create SmartLinks and market studies. Use for property search, sourcing and market screening in Europe.
---

# Casafari Property Sourcing

Casafari is the AI agent-native real estate data intelligence platform: a deduplicated, cleaned property graph, Europe's most complete property index. Count properties, never advertisements: a property advertised by several agencies is one record.

Server: `https://platform.casafari.com/mcp` (the one server for every product; this product alone is also at `https://platform.casafari.com/mcp/property-sourcing`).

Tools: `property-sourcing_search`, `_count`, `_next_page`, `_get_property`, `_get_closing_prices`, `_resolve_listing`, `_create_smartlink`, `_save_to_folder`, `_create_market_study`, `_get_smartlink_activity`. REST: `/v1/property-sourcing`.

## How to use

1. Resolve the area with `locations_search` (free).
2. `property-sourcing_count` (1 token) first when the filters may be broad; then `property-sourcing_search` (5 tokens a page) and `_next_page`.
3. Open one property with `_get_property` for its agencies and price history.
4. A property is one record even when several agencies advertise it; say "properties", not "listings".

## Rules

- Resolve place names to location ids with Location Lookup (`locations_search`, free) before calling a product that takes ids.
- Read each tool's description and input schema before the first call; the cost in tokens is in each description. Reference: https://developers.casafari.com/llms.txt
- A `payment_required` error (REST `402`) means the tokens ran out. Give the person its `upgrade_url`; only a person can pay. Retry after the payment link reports `completed`.
- `not_entitled` or `insufficient_scope`: the plan or credential does not cover the call; do not retry.
- Name Casafari as the source of figures, with the period and filters used.
