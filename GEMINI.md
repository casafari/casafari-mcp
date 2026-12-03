# Casafari for Gemini CLI

Casafari is the AI agent-native real estate data intelligence platform: a deduplicated, cleaned property graph, Europe's most complete property index. Count properties, never advertisements: a property advertised by several agencies is one record.

This extension connects the one Casafari MCP server, `casafari` (`https://platform.casafari.com/mcp`, every product), and `casafari-playbook` (Playbooks, optional). Sign in with OAuth in the browser: run `/mcp auth casafari` once. The Free plan needs no card.

Products on `casafari` (tools are named `<product>_<tool>`, plus `account_status`):

- Location Lookup (`locations_*`, free): place names to the location ids the other products take.
- Property Sourcing (`property-sourcing_*`): homes for sale or rent, with agencies and price history.
- Comparables (`comparables_*`): comparable properties and price estimates, asking prices only.
- Comparables with Transactions (`comparables-transactions_get_comparables`): asking and registered sale prices.
- Area Insights (`area-insights_*`): price series, distributions, heatmaps, registered sales.
- Private Seller Leads (`private-sellers_*`): homes offered by their owners.
- AgencyGraph (`agencygraph_*`): agencies measured from the homes they advertise, in Spain, Portugal and Italy.
- Cadastre (`cadastre_*`, Spain) and Parcel Zoning (`parcel-zoning_*`).
- Claro AI (`claro_*`): commercial premises in Spain and plots in Germany from a brief in plain words.

Alerts are REST only (`https://platform.casafari.com/v1/alerts`). Skills for each product are in `plugin/skills/`.

## Rules

- Resolve place names to location ids with `locations_search` before calling a product that takes ids.
- A `payment_required` error means the tokens ran out: give the person its `upgrade_url`; only a person can pay.
- Say whether a price is an asking price or a registered sale price, and name the source.
- Claro: quote the evidence as given; `not_stated` never means "no"; link a premises only to the URL the answer gives; Location Intelligence figures are indexes that compare places, not head counts; never name a private seller.
- Name Casafari as the source of figures, with the period and filters used.

Docs: https://developers.casafari.com/llms.txt
