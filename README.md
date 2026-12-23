# 🇵🇱 Polish Companies MCP Server – Compabase

[![MCP Protocol](https://img.shields.io/badge/MCP-2024--11--05-blue)](https://modelcontextprotocol.io)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Compabase](https://img.shields.io/badge/Powered_by-Compabase-orange)](https://compabase.com)
[![Docs](https://img.shields.io/badge/Docs-Interactive_Redoc-blue)](https://compabase.com/docs/mcp/)
[![Free Tier](https://img.shields.io/badge/Free_Tier-Available-brightgreen)](https://compabase.com/mcp)

**Compabase MCP** is a [Model Context Protocol](https://modelcontextprotocol.io) server that gives AI assistants – Claude, Cursor, Windsurf, VS Code, and any MCP-compatible client – direct access to **3 million+ Polish companies** from the **KRS (National Court Register)** and **CEIDG** registries, plus financials, people, rankings and <!-- registers:start -->55 public-register datasets: state aid (SUDOP), EU funds projects, EU direct-management grants (FTS), public tenders (BZP), energy licences (URE), public contracts (CRU), NFZ contracts, capital groups (GLEIF), NFZ waiting lists, trademarks (UPRP), CIT returns (Ministry of Finance), CAP agricultural payments, requests for quotation (Baza Konkurencyjności), bonds, emissions, medicinal products, food products, industrial designs, aeo, coal and gas excise intermediaries (PUESC), professional registers (tax advisers, audit firms, notaries), geological concessions, energy auctions, investment support, state ownership, current reports, patents and utility models (UPRP), product recalls, healthcare providers (RPWDL), telecom register (UKE), administrative fines, building permits, EU and KPO grant applications, public benefit status (OPP), company news, financial filings (RDF), rail punctuality (PKP PLK), places of business, UOKiK decisions, media mentions, housing prices, procurement appeal rulings (KIO), waste register (BDO), road transport licences (KREPTD), GPW listings, EU tenders (TED), court gazette notices (MSiG), sanctions and PEP lists, insolvency proceedings (KRZ), KNF licences, company website facts, secured liabilities, real estate, beneficial owners (CRBR), articles of association (RAR)<!-- registers:end -->.

Ask in plain language. The model maps prompts to structured tools over Streamable HTTP (JSON-RPC 2.0).

---

## Quick Start

You can connect **without a key**. The agent signs you up and writes `mcpk_…` into the client config after email confirmation.

**Cursor / Windsurf / VS Code** – `.cursor/mcp.json` (or the equivalent MCP JSON):

```json
{
  "mcpServers": {
    "compabase": {
      "url": "https://compabase.com/api/mcp"
    }
  }
}
```

Then ask the agent to sign you up (`request_signup` with your email). After you click the magic link, poll `check_signup` until `status: ready`. Restart the client if it does not hot-reload MCP config.

**Claude Desktop** – `claude_desktop_config.json` (after you have a key):

```json
{
  "mcpServers": {
    "compabase": {
      "url": "https://compabase.com/api/mcp",
      "headers": {
        "Authorization": "Bearer mcpk_YOUR_KEY_HERE"
      }
    }
  }
}
```

**Claude.ai (Web / Mobile Connectors)**:
- Go to **Settings → Connectors → Add Custom Connector**
- **URL**: `https://compabase.com/mcp?apiKey=mcpk_YOUR_KEY_HERE`
- **Authentication**: `None (Detected)` (key is passed in URL)

Keys can also be created in [Integrations → MCP](https://compabase.com/integrations?tab=mcp). MCP keys (`mcpk_…`) are separate from REST API keys (`cb_…`).

| Field | Value |
|-------|-------|
| Endpoint | `POST https://compabase.com/api/mcp` or `https://compabase.com/mcp` |
| Authentication | `Authorization: Bearer mcpk_…`, `X-API-Key: mcpk_…`, or `?apiKey=mcpk_…` |
| Protocol | MCP Streamable HTTP (JSON-RPC 2.0) |
| MCP version | `2024-11-05` |
| Server | `compabase` **1.6.2** |

---

## Example prompts

- Find active IT companies in Warsaw with revenue over 5 million PLN.
- What is the latest revenue and net profit of Allegro?
- List board members of the company with KRS 0000028860.
- How many active companies in mazowieckie have primary PKD starting with 62?
- What is the median revenue in PKD section J?
- Is Orlen listed on GPW? What is the ticker and P/E?

---

## Available tools

Live traffic is always `POST https://compabase.com/api/mcp` with `method: tools/call` and `params.name` set to the tool name. Identify a company with `name`, `krs`, or `nip` when a tool accepts them. Monetary filters default to PLN.

Full schemas: [`mcp.yaml`](mcp.yaml) · [interactive docs](https://compabase.com/docs/mcp/).

<!-- tools:start -->
92 tools on the full server (generated from the live `tools/list`).

### Onboarding (no key)

| Tool | Purpose |
|------|---------|
| `request_signup` | Start Compabase account setup for an email |
| `check_signup` | Poll a request_signup session |
| `list_plans` | List Compabase billing plans and limits |

### Company data

| Tool | Purpose |
|------|---------|
| `search_companies` | Search and filter Polish KRS companies (spółki) |
| `get_company` | Get company registry profile and headline financials for one latest filed period (`financials.period_to` / `financial_period_to`): revenue, profit, costs… |
| `get_financials` | Get full financial statement metrics per fiscal period |
| `get_company_people` | Get people associated with a company |
| `count_companies` | Count KRS companies matching given filters |
| `execute_sql` | Execute a read-only SQL SELECT query against the Compabase database |
| `get_company_rankings` | Get a company's revenue rank positions within its industry (PKD), region (voivodeship), and all of Poland |
| `get_financial_stats` | Get precomputed aggregate financial statistics for a sector, region, PKD branch, or country |

### Register enrichments

| Tool | Purpose |
|------|---------|
| `get_company_public_aid` | Get SUDOP public aid / grants for a company |
| `get_company_eu_funds` | Get European Funds (Fundusze Europejskie) projects for a company |
| `get_company_procurement` | Get European Commission FTS awards for a company |
| `get_company_public_tenders` | Get BZP public procurement data |
| `get_company_energy_licenses` | Get URE energy concessions for a company |
| `get_company_public_contracts` | Get contracts from Poland's Central Register of Contracts (CRU JSFP, Ministry of Finance) where the company is the contractor of a public-sector unit… |
| `get_company_nfz_contracts` | Get contracts between the company (as a healthcare provider) and Poland's National Health Fund (NFZ) |
| `get_company_group` | Get the corporate group of a Polish company from the global LEI register (GLEIF), supplemented with foreign corporate shareholders from KRS matched to it… |
| `get_company_nfz_queues` | Get NFZ (National Health Fund) waiting lists of a healthcare provider |
| `get_company_trademarks` | Get Polish Patent Office (UPRP) trademarks owned or applied for by the company |
| `get_company_corporate_tax` | Get corporate income tax (CIT) return data published by the Polish Ministry of Finance for the largest taxpayers (revenue above EUR 50 million), tax capital… |
| `get_company_agricultural_payments` | Get EU Common Agricultural Policy (CAP) payments received by a company, cooperative or producer group from the official beneficiary list of the Polish… |
| `get_company_purchase_inquiries` | Get requests for quotation the company published as a buyer in the Polish EU-funds competitiveness database (Baza Konkurencyjności) over the last two years |
| `get_company_bonds` | Get bonds of the company currently listed on Catalyst (GPW and BondSpot debt market): bond code, series, ISIN, market, outstanding value in trading and… |
| `get_company_emissions` | CO2 emissions of the company's installations (and aircraft/maritime operators) in the EU Emissions Trading System: installation, activity, permit, verified… |
| `get_company_medicinal_products` | Medicinal products (human and veterinary) authorised in Poland where the company is the marketing authorisation holder or a Polish manufacturer/importer… |
| `get_company_food_products` | Food supplements, fortified foods and foods for special purposes the company notified to the Chief Sanitary Inspectorate (GIS): count by category and product… |
| `get_company_industrial_designs` | Polish industrial designs (UPRP) held by the company: product, registration number, Locarno class, filing/registration date, protection end and status… |
| `get_company_aeo` | Authorised Economic Operator (AEO) status of the company: AEOC / AEOS / AEOF, effective date, issuing customs office |
| `get_company_excise_register` | Excise status of the company: whether it is on the official list of intermediary coal entities (coal) or intermediary gas entities (gas) kept by the Polish… |
| `get_company_professional_registers` | Professional register entries of the company or sole trader: tax adviser, company authorised to provide tax advice (KIDP), audit firm (PIBR) and notary… |
| `get_company_excise_register` | Excise status of the company: whether it is on the official list of intermediary coal entities (coal) or intermediary gas entities (gas) kept by the Polish… |
| `get_company_geological_concessions` | Geological concessions held by the company (Minister of Climate and Environment): oil and gas exploration/production, coal-bed methane, underground storage… |
| `get_company_energy_auctions` | Energy auctions won by the company (URE): renewable energy (AZ/AD), cogeneration premium, offshore wind and capacity market contracts |
| `get_company_investment_support` | Polish Investment Zone support decisions (CIT/PIT exemption for new investments) granted to the company: decision number, zone, date, maximum public aid in PLN |
| `get_company_state_ownership` | Whether the State Treasury is a shareholder of the company: share in % (when known) and who exercises the shareholder rights (ministry, government… |
| `get_company_current_reports` | Get current reports (ESPI and EBI) published by a company listed on GPW or NewConnect in the last two years: publication date and time, kind (ESPI or EBI)… |
| `get_company_patents` | Get Polish patents (inventions) and utility models held or applied for by the company at the Patent Office of the Republic of Poland (UPRP): title in Polish… |
| `get_company_product_recalls` | Get product recalls and safety actions involving the company: decisions of the Polish Chief Pharmaceutical Inspector (GIF) on medicinal products where the… |
| `get_company_healthcare` | Get the company's entry in the Polish register of healthcare providers (RPWDL): for medical entities the facilities it runs (hospital / inpatient /… |
| `get_company_telecom_register` | Get the company's entry in the Polish register of telecommunications undertakings kept by the Office of Electronic Communications (UKE): register number… |
| `get_company_penalties` | Administrative fines imposed on the company by the Polish Financial Supervision Authority (KNF) the President of the Personal Data Protection Office (UODO)… |
| `get_company_building_permits` | Building permits in which the company is the investor, from the Polish central register of building permit applications and decisions (RWDZ, GUNB), since… |
| `get_company_grant_applications` | Applications for EU-funds and KPO (Recovery Plan) grants filed by the company, taken from the published results lists of calls (FENG, FENX, FERS, KPO and… |
| `get_company_public_benefit` | Get public benefit organisation (OPP) status of a foundation or association |
| `get_company_news` | Get news the company published on its own website (and on Compabase): title, link, publication date and short description, newest first |
| `get_company_financial_documents` | Get the list of documents the company filed to the KRS Financial Documents Repository (RDF): document kind, period and format (XML or PDF), newest first |
| `get_company_market_environment` | Get the market environment of the company's industry (NAICS classification, else PKD 2007 class): a one-sentence summary (favourable / unfavourable / mixed /… |
| `get_company_rail_punctuality` | Get train punctuality of a Polish passenger rail carrier from PKP PLK open rail data: number of runs, share on time (arrival at the final station under 6… |
| `get_company_facilities` | Get the places of business of a company: plants, warehouses, shops and depots registered in BDO plus branches listed on its website (business_sites: name… |
| `get_company_competition_decisions` | Get decisions of the President of UOKiK (Polish Office of Competition and Consumer Protection) where the company is a party |
| `get_company_media_mentions` | Get articles about the company in Polish news media |
| `get_company_housing_prices` | Get residential developments of a property developer with asking prices from the mandatory daily price reports on dane.gov.pl |
| `get_company_procurement_disputes` | Get National Appeal Chamber (Krajowa Izba Odwoławcza, KIO) rulings in public procurement disputes involving the company |
| `get_company_waste_registry` | Get BDO waste and packaging register data |
| `get_company_transport_licenses` | Get road transport licences from the KREPTD register (GITD) |
| `get_company_stock_market` | Get Warsaw Stock Exchange listing for a company |
| `get_company_eu_tenders` | Get TED EU-threshold public procurement |
| `get_company_court_gazette` | Get Court and Commercial Gazette (MSiG) notices for one company |
| `get_company_sanctions` | Sanctions and PEP screening for one company. entries[] with kind=entity: the company itself on a sanctions list (MSWiA, EU, US, UK, World Bank), matched by… |
| `get_company_debt_registry` | Get KRZ insolvency / restructuring proceedings |
| `get_company_financial_supervision` | KNF register (Polish Financial Supervision Authority): licences and entries of a financial company |
| `get_company_website_facts` | Facts read from the company's own website: opening hours (per weekday), branches/locations with addresses, offer (CPV divisions plus short product/service… |
| `get_company_procurement_counterparties` | Public procurement counterparties of a company from BZP, TED and CRU: the buyers it most often wins contracts from, the contractors it most often awards… |
| `get_company_filing_timeliness` | Financial statement filing timeliness from KRS register entries (date each annual statement was filed) and the Financial Document Repository: for each recent… |
| `get_company_secured_liabilities` | Secured liabilities from the latest financial-statement notes (period ending 2025+): mortgages (hipoteki), registered / financial pledges (zastawy)… |
| `get_company_real_estate` | Company real estate from the latest financial statement (period ending 2025+): land incl. perpetual usufruct, buildings and premises, investment property… |
| `get_company_beneficiaries` | Get CRBR beneficial owners for a KRS company |
| `get_company_articles` | Get full text of the company's articles of association or statute (umowa spółki / statut) from RAR (Repozytorium Akt Rejestrowych) |

### Account (do not use the request limit)

| Tool | Purpose |
|------|---------|
| `get_usage` | Get current billing period usage and remaining quota |
| `get_plan` | Get the user's active billing plan details |
| `list_watchlist` | List companies on the user's watchlist with company data (name, KRS, NIP, revenue, city) |
| `add_to_watchlist` | Add a company to the user's watchlist |
| `remove_from_watchlist` | Remove a company from the user's watchlist |
| `list_api_keys` | List all active REST API keys (cb_…) for the user's account |
| `create_api_key` | Create a new REST API key (cb_…) |
| `delete_api_key` | Revoke (deactivate) a REST API key by its ID |
| `list_mcp_keys` | List all active MCP keys (mcpk_…) for the user's account |
| `create_mcp_key` | Create a new MCP key (mcpk_…) |
| `delete_mcp_key` | Revoke (deactivate) an MCP key by its ID |
| `export_companies` | Bulk file export of companies matching filters (CSV / XLSX / JSON) |
| `upgrade_plan` | Create a Stripe Checkout session for a plan upgrade |
| `set_webhook_url` | Configure, view, or remove webhook for watchlist event notifications |
| `get_byok_keys` | List configured Bring-Your-Own-Key (BYOK) provider keys status |
| `set_byok_key` | Add or update a BYOK provider API key |
| `delete_byok_key` | Remove a configured BYOK provider key |
| `add_watchlist_batch` | Add multiple companies to watchlist in one call |
| `set_notification_preferences` | Get or update email notification preferences for watchlist changes |

### Other

| Tool | Purpose |
|------|---------|
| `get_niche_overview` | Get an overview of a market niche (NAICS 6-digit, Compabase AI classification of what companies actually do): market size by year (sum of revenue and EBITDA… |
| `list_my_lists` | Lists of the signed-in user's companies (tab „Listy”): every company export from /companies and every data set delivered by Compabase is saved as a list |
| `get_my_list_companies` | Companies on one of the user's lists (list_id from list_my_lists): name, KRS/NIP, KRS or JDG, city, region, niche, revenue, net profit, e-mail, website, phone |
<!-- tools:end -->

---

## Quota

**Data tools** (search, financials, enrichments, SQL): each successful `tools/call` uses one request from the plan's monthly `api_requests` limit – one pool shared with the [Compabase REST API](https://github.com/ContentWriterco/Compabase-API).

**Account tools** do not use the request limit. `export_companies` consumes `export_companies` instead.

Plans also cap requests per minute and per day, and the number of rows `execute_sql` returns per day.

`initialize`, `tools/list`, and `ping` do not consume quota. Limits reset with the billing period.

| Plan | API + MCP requests / month | Exports |
|------|----------------------------|---------|
| Free | 100 | 50 |
| Pro | 5 000 | 1 000 |
| Scale | 100 000 | 20 000 |
| Enterprise | Custom | Custom |

See [compabase.com/pricing](https://compabase.com/pricing).

---

## Protocol

| Property | Value |
|----------|-------|
| Endpoint | `POST https://compabase.com/api/mcp` |
| Transport | Streamable HTTP |
| Protocol version | `2024-11-05` |
| Capabilities | `tools` |
| Server name | `compabase` |
| Server version | `1.6.2` |

| Method | Description |
|--------|-------------|
| `initialize` | Handshake |
| `tools/list` | Tools and schemas |
| `tools/call` | Execute a tool |
| `ping` | Keep-alive |
| `notifications/initialized` | Client ready |

---

## Related

- **[Compabase REST API](https://github.com/ContentWriterco/compabase-api)** – OpenAPI 3.1 (`v1.yaml`)
- **[Interactive API docs](https://compabase.com/docs/)**
- **[Interactive MCP docs](https://compabase.com/docs/mcp/)**
- **[compabase.com](https://compabase.com)**

---

## License

MIT

## Gemini CLI

```bash
gemini extensions install https://github.com/ContentWriterco/Compabase-MCP
```

On first use Gemini CLI opens the Compabase sign-in page (OAuth). Run `/mcp auth compabase` if it does not.

## Claude Code plugin

This repository is also a Claude Code plugin (MCP server + skill):

```
/plugin marketplace add ContentWriterco/Compabase-MCP
/plugin install compabase@compabase-plugins
```

## Setup guides

Step-by-step setup guides for Claude, ChatGPT, Gemini, Grok, Le Chat, Perplexity, Cursor, VS Code and Claude Code: https://compabase.com/docs/mcp/connect/
