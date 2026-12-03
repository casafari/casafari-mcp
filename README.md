<p align="center">
  <img src="assets/banner.svg" alt="Casafari MCP: property data intelligence, built for AI agents" width="100%">
</p>

<p align="center">
  <a href="https://claude.ai/directory/claro-ai-by-casafari"><img alt="In Claude's Connectors Directory" src="https://img.shields.io/badge/Claude-Connectors%20Directory-d97757"></a>
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers?search=casafari"><img alt="MCP Registry" src="https://img.shields.io/badge/MCP%20Registry-com.casafari-6a5596"></a>
  <a href="https://developers.casafari.com"><img alt="Docs" src="https://img.shields.io/badge/docs-developers.casafari.com-2a2140"></a>
  <a href="https://platform.casafari.com/console/"><img alt="Free plan" src="https://img.shields.io/badge/sign%20up-free%2C%20no%20card-d9b25f"></a>
  <a href="LICENSE"><img alt="Licence" src="https://img.shields.io/badge/licence-Apache--2.0-555"></a>
</p>

# Casafari MCP

**Property data intelligence, built for AI agents.** Casafari is the AI agent-native real estate data intelligence platform. Deduplicated, cleaned property graph. Europe's most complete property index.

Connect Claude, ChatGPT, Cursor, VS Code, Gemini CLI or your own agent to **one MCP server for every product**, `https://platform.casafari.com/mcp`: property sourcing, comparables and price estimates, registered sale prices, area insights, private seller leads, agency analysis (AgencyGraph), Spanish cadastre, parcel zoning, location lookup, and **Claro AI**, which finds commercial premises from a brief in plain words. Sign in with OAuth in the browser; there is no key to copy. Sign up is free, no card: the Free plan includes the usual free tokens to try every product.

```text
/plugin marketplace add casafari/casafari-mcp
/plugin install casafari@casafari
```

<sub>That is the whole setup in Claude Code. Every other client is below.</sub>

## Now in Claude's Connectors Directory

[![Claro AI by Casafari in Claude's Connectors Directory](assets/claude-directory.png)](https://claude.ai/directory/claro-ai-by-casafari)

Claro AI is listed in [Claude's Connectors Directory](https://claude.ai/directory/claro-ai-by-casafari): open it in Claude, click **Add**, sign in with your Casafari platform account, and ask.

Claro also searches plots of land in Germany by what their own text says may be built: see the [sample report on commercial plots in Germany](https://casafari.github.io/casafari-mcp/reports/german-plots.html), with counts per Land and four searches run on the live service.

## Now in the Cursor Directory

[![Casafari in the Cursor Directory](assets/screenshots/cursor-directory.png)](https://cursor.directory/plugins/casafari)

Casafari is listed in the [Cursor Directory](https://cursor.directory/plugins/casafari): open it, click **Add to Cursor** next to a server, and sign in with your Casafari platform account.

## Claro AI in Claude: real sessions

Three moments from real Claude sessions with the Claro AI connector, recorded on 16 October 2026.

**Claude sees the tools.** Ask what Claro can do and Claude lists its tools, from a brief in plain words to Location Intelligence for any point in Spain.

<img src="assets/screenshots/claude-what-claro-can-do.png" alt="Claude listing the Claro AI tools available in the chat" width="720">

**A brief becomes a ranked shortlist.** *"Specialty coffee shop, retail for rent in Valencia, 40-120 m², street level with shop window, cafetería licence, busy street or near offices and universities, under €3,500 a month."* Claro finds 546 matching premises, and Claude walks through the best six with rent, size, licence, footfall, residents and the cafés already nearby.

<img src="assets/screenshots/claude-coffee-valencia-answer.png" alt="Claude answering a specialty coffee brief in Valencia with six premises from Claro AI" width="100%">

**A committee-ready report, in one conversation.** For a mid-size fitness club across the Madrid and Barcelona metros, Claude screens 483 matches down to seven candidates, scores them, and writes a dossier per site: the case for it, the figures behind it and what due diligence must confirm.

<img src="assets/screenshots/claude-fitness-report.png" alt="Claude's site selection report for a fitness club, with a dossier for Calle de Alcalá 332, Madrid" width="100%">

### Example reports

All six are also on the developer hub, with a short brief for each: **[developers.casafari.com/docs/claro/examples](https://developers.casafari.com/docs/claro/examples)**.

Each report was written by Claude from Claro AI data in a single chat. Open either one in your browser; each is one self-contained page.

| | |
|---|---|
| [<img src="assets/screenshots/report-fitness-cover.png" alt="Site Selection Report, mid-size fitness club" width="380">](https://casafari.github.io/casafari-mcp/examples/claude-reports/fitness-club-madrid-barcelona.html) | **[Site Selection Report: mid-size fitness club, Madrid and Barcelona metros](https://casafari.github.io/casafari-mcp/examples/claude-reports/fitness-club-madrid-barcelona.html)**<br>483 matches in 45 municipalities of 50,000+ people, ranked on residents per nearby gym; a weighted scoring matrix; seven site dossiers; risks and next steps. |
| [<img src="assets/screenshots/report-coffee-cover.png" alt="Six doors for a specialty coffee shop in València" width="380">](https://casafari.github.io/casafari-mcp/examples/claude-reports/specialty-coffee-valencia.html) | **[Six doors for a specialty coffee shop in València](https://casafari.github.io/casafari-mcp/examples/claude-reports/specialty-coffee-valencia.html)**<br>546 matches, the six best fits mapped by footfall against rent, who walks past and when, what the neighbourhood earns, and where the València rental market is heading. |
| [<img src="assets/screenshots/report-smash-burgers-madrid-barcelona-cover.png" alt="Six kitchens ready to smash in Madrid and Barcelona" width="380">](https://casafari.github.io/casafari-mcp/examples/claude-reports/smash-burgers-madrid-barcelona.html) | **[Six kitchens ready to smash in Madrid and Barcelona](https://casafari.github.io/casafari-mcp/examples/claude-reports/smash-burgers-madrid-barcelona.html)**<br>2,296 restaurant premises screened for a working smoke outlet and a young, evening-and-weekend crowd; six kitchens scored out of 100, with rent, key money, licence class and the competition within 500 m. |
| [<img src="assets/screenshots/report-specialty-coffee-valencia-site-report-cover.png" alt="Specialty coffee in València: site report" width="380">](https://casafari.github.io/casafari-mcp/examples/claude-reports/specialty-coffee-valencia-site-report.html) | **[Specialty coffee in València: site report](https://casafari.github.io/casafari-mcp/examples/claude-reports/specialty-coffee-valencia-site-report.html)**<br>546 street-level premises ranked for a takeaway-first coffee bar: morning crowd, regulars who live nearby, a shop window and a licence; the Spanish branded-coffee market in figures. |
| [<img src="assets/screenshots/report-kfz-pruefstellen-gewerbegrundstuecke-cover.png" alt="Sechs Gewerbegrundstücke für eine Kfz-Prüfstelle (German)" width="380">](https://casafari.github.io/casafari-mcp/examples/claude-reports/kfz-pruefstellen-gewerbegrundstuecke.html) | **[Sechs Gewerbegrundstücke für eine Kfz-Prüfstelle (German)](https://casafari.github.io/casafari-mcp/examples/claude-reports/kfz-pruefstellen-gewerbegrundstuecke.html)**<br>Commercial plots in Germany: 1,279 serviced plots of 1,500–6,000 m² narrowed to six for a vehicle inspection centre, with planning status, plot shape, road access, a sample site layout and a checklist for the site visit. |
| [<img src="assets/screenshots/report-fitness-company-spain-madrid-barcelona-cover.png" alt="Fitness Company Spain: site opportunities in Madrid and Barcelona" width="380">](https://casafari.github.io/casafari-mcp/examples/claude-reports/fitness-company-spain-madrid-barcelona.html) | **[Fitness Company Spain: site opportunities in Madrid and Barcelona](https://casafari.github.io/casafari-mcp/examples/claude-reports/fitness-company-spain-madrid-barcelona.html)**<br>197 premises of 1,200–3,000 m² screened against the large-box format the company builds in Spain and the member it is built for; four doors that fit, with the rules, the scoring and a dossier per site. |
| [<img src="assets/screenshots/report-smash-burger-network-gaps-palma-cover.png" alt="Smash burger network gaps in Palma de Mallorca" width="380">](https://casafari.github.io/casafari-mcp/examples/claude-reports/smash-burger-network-gaps-palma.html) | **[Smash burger network gaps in Palma de Mallorca](https://casafari.github.io/casafari-mcp/examples/claude-reports/smash-burger-network-gaps-palma.html)**<br>7 restaurant-ready premises checked on foot against seven national burger chains: one is clear on a verified address, in Son Gotleu; the centre is taken, the gap is east, where apartment asking prices rose 12.5% in a year. |
| [<img src="assets/screenshots/report-mixed-use-building-malaga-old-town-cover.png" alt="A shop and six flats in Málaga’s old town: which half carries the yield?" width="380">](https://casafari.github.io/casafari-mcp/examples/claude-reports/mixed-use-building-malaga-old-town.html) | **[A shop and six flats in Málaga’s old town: which half carries the yield?](https://casafari.github.io/casafari-mcp/examples/claude-reports/mixed-use-building-malaga-old-town.html)**<br>A mixed-use building near Plaza de la Merced priced half by half: about €13,116 a month in gross rent against an asking value of about €2.73m (5.8% gross); the flats bring 82% of the rent, the shop yields 8.1% against 5.4%. |
| [<img src="assets/screenshots/report-kfz-pruefstelle-gewerbegrundstuecke-bayern-baden-wuerttemberg-cover.png" alt="Fünf Gewerbegrundstücke für eine Kfz-Prüfstelle in Bayern und Baden-Württemberg (German)" width="380">](https://casafari.github.io/casafari-mcp/examples/claude-reports/kfz-pruefstelle-gewerbegrundstuecke-bayern-baden-wuerttemberg.html) | **[Fünf Gewerbegrundstücke für eine Kfz-Prüfstelle in Bayern und Baden-Württemberg (German)](https://casafari.github.io/casafari-mcp/examples/claude-reports/kfz-pruefstelle-gewerbegrundstuecke-bayern-baden-wuerttemberg.html)**<br>Commercial plots in Germany: 41 serviced GE and GI plots of 2,000–4,000 m² near a motorway or federal road; the top five opened in full and ranked with three years of house prices and supply within 10 km. Lichtenfels leads at €85/m² on the A73. |
| [<img src="assets/screenshots/report-rental-yields-catalonia-valencia-balearics-2026-cover.png" alt="Rental yields in Catalonia, Valencia and the Balearic Islands (2026)" width="380">](https://casafari.github.io/casafari-mcp/examples/claude-reports/rental-yields-catalonia-valencia-balearics-2026.html) | **[Rental yields in Catalonia, Valencia and the Balearic Islands (2026)](https://casafari.github.io/casafari-mcp/examples/claude-reports/rental-yields-catalonia-valencia-balearics-2026.html)**<br>Built from Area Insights heatmaps (<code>locations_search</code>, <code>get_heatmap</code>) for apartment asking prices and rents in 127 comarcas, towns and islands, turned into gross yields (rent per m² × 12 ÷ price per m²); Claro AI adds <code>claro_explain_location</code> around the provincial capitals and <code>claro_search_premises</code> for tenanted retail for sale. |

<sub>Edited for publication only to remove portal names and a client's name. Figures are Claro AI's: asking prices; footfall is an index for comparing places, not a head count.</sub>

## One brief, one honest answer

A real call to Claro AI, run on 16 October 2026:

> **"Specialty coffee shop in Barcelona, street level, 60-120 m², smoke outlet, rent under 4,000 euros a month"**

Claro reads the brief into criteria, checks every commercial premises for rent in Barcelona against each one, and counts exactly:

| | |
|---|---|
| **1,025** premises | contradict no criterion |
| **69** of them | state every criterion in their own words |
| **956** | leave something unsaid: marked *not stated*, never *no* |

The top result, as the agent receives it:

> **Shell unit in La Marina de Port, Barcelona** · 98 m² · **€1,650 a month**
> ✅ price · ✅ size · ✅ street level · ✅ smoke outlet · ✅ suited to a café
> Facts read from its own text: shop window, 6.22 m frontage, 3.74 m ceiling.
> Around it: footfall index 99,070 within a 5-minute walk (weekdays 105,429, weekends 82,931), 24,511 residents within a 10-minute walk, 3 cafés nearby.
> Every figure carries its unit, source and vintage. The link goes to the agency's own page.

And the same answer as data, ready to chart:

```mermaid
xychart-beta
    title "What each criterion leaves out (1,025 matches)"
    x-axis ["Suited to a café", "Smoke outlet", "Street level", "Price", "Size"]
    y-axis "Premises that state it" 0 --> 1100
    bar [262, 342, 387, 927, 1001]
```

```mermaid
xychart-beta
    title "Asking rents, retail 60-120 m², Barcelona (963 with a stated rent)"
    x-axis ["<1k", "1-2k", "2-3k", "3-4k", "4-5k", "5-6k", "6-7k", "7-8k", "8-9k", "9k+"]
    y-axis "Premises" 0 --> 520
    bar [235, 496, 162, 30, 14, 4, 6, 2, 0, 14]
```

<sub>Median asking rent €1,400 a month. 927 of 963 fit the €4,000 budget. Asking prices, each unit counted once.</sub>


## How it fits together

```mermaid
flowchart LR
    A["Your agent<br/>Claude · ChatGPT · Cursor<br/>VS Code · Gemini CLI · custom"] -- "OAuth 2.1<br/>or cf_sk_ key" --> P(("platform.casafari.com/mcp<br/>one server, every product"))
    P --> S["Property Sourcing"]
    P --> C["Comparables<br/>(+ with Transactions)"]
    P --> I["Area Insights"]
    P --> V["Private Seller Leads"]
    P --> G["AgencyGraph"]
    P --> K["Claro AI"]
    P --> X["Cadastre · Parcel Zoning<br/>Location Lookup"]
    S & C & I & V & G & K & X --> D[("Casafari property graph<br/>one record per property,<br/>with its full history")]
```

One account, one key and one balance of tokens work on every product. Location Lookup is free and gives the location ids the other products take. Each call's cost in tokens is in its tool description.

## What you can ask

| Ask your agent | Product |
|---|---|
| *"Find 3-bedroom flats for sale under €600,000 in Lisbon's Estrela parish with a terrace."* | Property Sourcing |
| *"What is a 3-bedroom flat of 110 m² near Avenida da Liberdade, Lisbon, worth? Use comparables within 1 km."* | Comparables (asking prices) |
| *"What did flats near Plaza Mayor in Madrid actually sell for last year?"* | Comparables with Transactions (registered prices) |
| *"How has the asking price per m² of flats in Valencia moved over the last three years?"* | Area Insights |
| *"Which owners in Cascais put their house up for sale this week without an agency?"* | Private Seller Leads |
| *"Rank the agencies in Málaga city by homes advertised, with their price cuts."* | AgencyGraph |
| *"Find corner units in Madrid with a smoke outlet and no burger chain within 300 m."* | Claro AI |
| *"What is the cadastral reference value of this property in Seville?"* | Cadastre |
| *"What's the location id for Málaga?"* | Location Lookup |

## The servers

| Name | URL | What it is |
|---|---|---|
| `casafari` | `https://platform.casafari.com/mcp` | **The one server for every product (recommended).** Tools are named `<product>_<tool>`, plus `account_status`. Server card: `https://platform.casafari.com/mcp/.well-known/mcp/server-card.json`. |
| `casafari-playbook` | `https://platform.casafari.com/mcp/playbook` | Playbooks: a second, optional connector that plans and runs multi-step jobs across products. Planning is free; a run needs OAuth sign-in. |

Products on the one server:

| Product | Tools | Also its own server |
|---|---|---|
| Location Lookup | `locations_search`, `locations_get` (free) | `/mcp/locations` |
| Property Sourcing | `property-sourcing_search`, `_count`, `_next_page`, `_get_property`, `_get_closing_prices`, `_resolve_listing`, `_create_smartlink`, `_save_to_folder`, `_create_market_study`, `_get_smartlink_activity` | `/mcp/property-sourcing` |
| Comparables (asking prices) | `comparables_get_comparables`, `comparables_get_new_development_comparables` | `/mcp/comparables` |
| Comparables with Transactions (asking + registered prices) | `comparables-transactions_get_comparables` | `/mcp/comparables-transactions` |
| Area Insights | price, bedroom and time-on-market distributions, time series, heatmaps, and registered sales (`_get_sales_time_series`, `_get_sales_average_prices`, `_count_sales_by_type`) | `/mcp/area-insights` |
| Private Seller Leads | `private-sellers_search`, `_get_listing`, `_coverage` | `/mcp/private-sellers` |
| AgencyGraph (Spain, Portugal, Italy) | `agencygraph_*`: coverage, resolve agency, profile, area benchmark, market share, territory, network, screens, changes | `/mcp/agencygraph` |
| Cadastre (Spain) | `cadastre_find`, `_get_property`, `_reference_value`, `_area_values`, `_zone_quotation` | `/mcp/cadastre` |
| Parcel Zoning | `parcel-zoning_lookup`, `_coverage` | `/mcp/parcel-zoning` |
| Claro AI | commercial premises in Spain and plots in Germany from a plain-words brief (`claro_*`, 9 tools) | `/mcp/claro` |

**Alerts** (new properties and price changes delivered to your webhook) are REST only for now: `https://platform.casafari.com/v1/alerts`, on every plan including Free. See https://developers.casafari.com/docs/alerts. High Potential Seller Leads is REST only too.

MCP clients sign in with OAuth 2.1 in the browser: the server answers `401` with a `WWW-Authenticate` header that points to its protected-resource metadata, and a client discovers the rest from there. Unattended agents use a platform API key instead (`cf_sk_...`, as `Authorization: Bearer` or `X-API-Key`).

## Connect

Add the one server, `https://platform.casafari.com/mcp`. Docs for every client: https://developers.casafari.com/docs/connect.md

### Claude (claude.ai and desktop)

Settings, Connectors, add a custom connector, paste `https://platform.casafari.com/mcp` and sign in. Optionally add `https://platform.casafari.com/mcp/playbook` for Playbooks.

### Claude Code

Install the plugin from this repository (the one server, Playbooks and the skills):

```bash
claude plugin marketplace add casafari/casafari-mcp
claude plugin install casafari@casafari
```

Or add the server yourself, then run `/mcp` to sign in:

```bash
claude mcp add --transport http casafari https://platform.casafari.com/mcp
```

Docs: https://code.claude.com/docs/en/plugins and https://code.claude.com/docs/en/mcp

### Cursor

From the [Cursor Directory](https://cursor.directory/plugins/casafari), or one click: [casafari](cursor://anysphere.cursor-deeplink/mcp/install?name=casafari&config=eyJ1cmwiOiJodHRwczovL3BsYXRmb3JtLmNhc2FmYXJpLmNvbS9tY3AifQ==) · [casafari-playbook](cursor://anysphere.cursor-deeplink/mcp/install?name=casafari-playbook&config=eyJ1cmwiOiJodHRwczovL3BsYXRmb3JtLmNhc2FmYXJpLmNvbS9tY3AvcGxheWJvb2sifQ==).

Or put this in `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "casafari": { "url": "https://platform.casafari.com/mcp" }
  }
}
```

This repository is also a Cursor plugin (`.cursor-plugin/plugin.json`, `mcp.json`, `plugin/skills/`), see https://cursor.com/docs/plugins.

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "casafari": { "type": "http", "url": "https://platform.casafari.com/mcp" }
  }
}
```

### ChatGPT

Search for **Casafari** in ChatGPT's apps once it is listed, or turn on Developer mode (Apps and Connectors, advanced settings), create a connector with `https://platform.casafari.com/mcp`, choose OAuth and sign in.

### Gemini CLI

```bash
gemini extensions install https://github.com/casafari/casafari-mcp
```

Then run `/mcp auth casafari` inside Gemini CLI. Or: `gemini mcp add --transport http casafari https://platform.casafari.com/mcp`.

### Any other MCP client

Any client that supports remote MCP servers over Streamable HTTP with OAuth works: give it `https://platform.casafari.com/mcp`. Each product is also its own server at `https://platform.casafari.com/mcp/<product>` if you want only one.

### AWS: Kiro, Amazon Quick and Amazon Bedrock AgentCore Gateway

Kiro and Amazon Quick take a server URL and sign in with OAuth, like the clients above. Amazon Bedrock AgentCore Gateway adds each server as an MCP server target and sends a platform API key (`X-API-Key`) that it keeps in AgentCore Identity. Steps for all three: https://developers.casafari.com/docs/aws

Runnable sample in Python: [`examples/aws-agentcore`](examples/aws-agentcore) creates a gateway with Location Lookup, Comparables and Area Insights as targets and asks a Strands Agents agent one question through it. Tool calls spend tokens from your Casafari account (Location Lookup is free) and the gateway and model cost AWS charges; its README lists both.

## REST quick start

Base URL `https://platform.casafari.com/v1`, OpenAPI at https://platform.casafari.com/v1/openapi.json (one per product at `/v1/<product>/openapi.json`, Claro at https://platform.casafari.com/v1/claro/openapi.json). Send the key as `Authorization: Bearer` or `X-API-Key`, never in a query string.

```bash
export CASAFARI_API_KEY=cf_sk_...   # from https://platform.casafari.com/console/

# Location Lookup (free)
curl -H "Authorization: Bearer $CASAFARI_API_KEY" \
  "https://platform.casafari.com/v1/locations/search?query=Madrid&country=ES"

# Comparables
curl -X POST https://platform.casafari.com/v1/comparables/search \
  -H "Authorization: Bearer $CASAFARI_API_KEY" -H "Content-Type: application/json" \
  -d '{"operation":"sale","comparables_types":["apartment"],"comparables_count":5,
       "location_boundary":{"circle":{"distance":1,"target_point":{"coordinates":{"latitude":40.4168,"longitude":-3.7038}}}}}'
```

Full examples in [`examples/`](examples): [curl](examples/curl.sh), [Python](examples/python.py) and [TypeScript](examples/typescript.ts), each a Location Lookup, a Comparables call and a Claro search.

Existing Casafari clients use the same MCP server (with a contract, on the Custom plan) and keep api.casafari.com for REST, with no linking or migration.

## What is in this repository

| Path | For |
|---|---|
| `plugin/` (`.claude-plugin/plugin.json`, `.mcp.json`, `skills/`, icon), `.claude-plugin/marketplace.json` | Claude Code plugin and self-hosted marketplace |
| `.cursor-plugin/plugin.json`, `mcp.json`, `plugin/skills/` | Cursor plugin |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension |
| `examples/` | REST examples; `examples/aws-agentcore/`, the Amazon Bedrock AgentCore Gateway sample |

Skills: `casafari-property-sourcing`, `casafari-comparables`, `casafari-area-insights`, `casafari-private-sellers`, `casafari-agencygraph`, `casafari-locations`, `casafari-claro`.

## Links

- Docs: https://developers.casafari.com (machine-readable: https://developers.casafari.com/llms.txt)
- Example reports: https://developers.casafari.com/docs/claro/examples
- Platform and console: https://platform.casafari.com
- Terms: https://developers.casafari.com/legal/platform-terms
- Contact: platform@casafari.com
- Security: see [SECURITY.md](SECURITY.md)

Licensed under the [Apache License 2.0](LICENSE).
