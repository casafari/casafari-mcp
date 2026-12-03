---
name: casafari-comparables
description: Value a home with Casafari Comparables: comparable properties on the market around a point or address, with asking prices and a price estimate, plus new-development comparables. Asking prices only; for registered sale prices use Comparables with Transactions. Use for valuation, comp analysis and fair-price checks in Europe.
---

# Casafari Comparables

Casafari is the AI agent-native real estate data intelligence platform: a deduplicated, cleaned property graph, Europe's most complete property index. Count properties, never advertisements: a property advertised by several agencies is one record.

Server: `https://platform.casafari.com/mcp` (the one server for every product; this product alone is also at `https://platform.casafari.com/mcp/comparables`).

Tools: `comparables_get_comparables` (25 tokens), `comparables_get_new_development_comparables`. REST: `POST https://platform.casafari.com/v1/comparables/search`.

Comparables returns **asking prices only**, never registered or closing prices. Registered sale prices are a separate product, **Comparables with Transactions** (`comparables-transactions_get_comparables`, 65 tokens, asking and registered prices).

## How to use

1. Get the subject's point: coordinates or an address. A circle (`location_boundary.circle` with `target_point` and `distance` in km) or a closed polygon bounds the search.
2. Set `operation` (`sale` or `rent`) and `comparables_types` (for example `apartment`, `house`, `retail`, `office`).
3. For commercial types, `total_area` in square metres is required.
4. Tight radius (0.5 to 1 km) in cities, wider (2 to 5 km) in rural areas.
5. Report the estimate range together with the comparables behind it, the radius and the filters, and say they are asking prices.

## Rules

- Resolve place names to location ids with Location Lookup (`locations_search`, free) before calling a product that takes ids.
- Read each tool's description and input schema before the first call; the cost in tokens is in each description. Reference: https://developers.casafari.com/llms.txt
- A `payment_required` error (REST `402`) means the tokens ran out. Give the person its `upgrade_url`; only a person can pay. Retry after the payment link reports `completed`.
- `not_entitled` or `insufficient_scope`: the plan or credential does not cover the call; do not retry.
- Name Casafari as the source of figures, with the period and filters used.
