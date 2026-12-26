# EU TED Contract Awards API for AI agents

[Preview a real award and build your first query](https://global-industrial-data-awards.ksy2728.chatgpt.site/) · No sign-in or paid call required for the preview.

## Four historical procurement products (December 2026)

Global Industrial Data offers four selected historical TED award and supplier research products. They may overlap and must not be summed as unique contracts. No product provides live tenders, complete market coverage or proof of payment.

| Product | Verified selected scope | Free source evidence | Apify product |
| --- | --- | --- | --- |
| EU TED contract awards | 1,008 contracts from 600 notices in Poland, Finland and Norway | [Preview](https://global-industrial-data-awards.ksy2728.chatgpt.site/#try) | [Actor](https://apify.com/jurisdictional_coquina/eu-contract-awards-supplier-database) |
| Transformer awards & supplier intelligence | 39 contracts; 12 buyer–supplier relationships in Poland and Finland | [Free evidence CSV and query](https://global-industrial-data-awards.ksy2728.chatgpt.site/transformer-intelligence/) | [Actor](https://apify.com/jurisdictional_coquina/european-transformer-awards-intelligence) |
| Power cable awards & supplier intelligence | 28 contracts; 15 supplier/CPV portfolios in Poland | [Free evidence CSV and query](https://global-industrial-data-awards.ksy2728.chatgpt.site/power-cable-intelligence/) | [Actor](https://apify.com/jurisdictional_coquina/european-power-cable-awards-intelligence) |
| Historical industrial company & supplier lookup | 589 historical entities linked to selected Polish, Finnish and Norwegian TED awards | [Free entity JSON](https://global-industrial-data-awards.ksy2728.chatgpt.site/industrial-company-lookup/sample.json) | [Actor](https://apify.com/jurisdictional_coquina/european-industrial-company-supplier-lookup) |

The 34 CPV 31170000 records discussed later are a broader general Actor sample, distinct from the 39-contract specialty product. See the separate data scope and billing unit.

## Verify one transformer supplier for free

[Follow the worked supplier-verification case](https://global-industrial-data-awards.ksy2728.chatgpt.site/supplier-verification/). Match the historical selected supplier in the TED award excerpt to the same legal name and national registry ID in the entity excerpt (Polish KRS 0000062242, TED notice 851513-2026). Review the two static files and original notice without payment or signing in. The reported tender amount is not a payment, the evidence is historical, and the matching records are not total-market counts.

### Optional one-result lookup using your own Apify account

Use the [lookup-only MCP configuration](mcp.lookup.example.json) and [one-entity input](lookup-one.json) after reviewing permissions and current prices. The input filters historical suppliers by exact national registry identifier, limits results to one entity and sets a $0.003 result-event input cap. It has been checked against the publicly declared input schema; no paid run was performed to prepare it. Set a **separate** platform maximum charge in the client or Apify Console before running. Do not assume that the input cap covers every platform fee. Ask the customer to authorize any paid run, then make at most one run. Reuse only that run's own result; no automatic retry. The example is not a live certification or proof a new paid query returns the sample.

### If the named lookup tool does not expose a platform cap

Use the optional [generic capped-call MCP configuration](mcp.lookup.capped.example.json) and [complete one-entity call-actor arguments](lookup-one.capped.json). The generic call-actor tool is **not** an Actor allowlist; review permissions and authorize only Actor ID `gRwgDFtYdhU3C7Dve`. If your client cannot restrict the request to that ID, set the separate platform cap, or ask for your approval before a paid run, do not execute. The argument JSON sets one entity, a USD 0.003 result-event input cap, and `callOptions.maxTotalChargeUsd: 0.01` for the platform pay-per-event cap, not an all-cost guarantee. Check current pricing and any account or storage fees. Execute at most once after approval, then read only that run's own result. If still pending, check the same run; on error or empty output, stop without retrying or paginating. The exact-ID input and generic tool arguments passed schema checks. A prior owned-account MCP test verified the platform cap using a different input; this is not evidence of a new successful paid lookup or of external customer authentication.

All four products are listed on Apify Store. The [MCP Registry 1.2.0 configuration](server.json) includes company lookup alongside historical awards, transformers and power cables. Refresh your client configuration if you still see only three products. The lookup-only example remains available.

### Step 1 — discover without a paid run

Connect the [discovery-only MCP example](mcp.discovery.example.json) using Apify’s official hosted endpoint. It exposes `fetch-actor-details` and `search-actors` only, no Actor execution. Apify documents that these discovery tools do not require an account. Ask for an exact Actor name, declared pricing and schemas. No credential is embedded.

[Check one transformer supplier against a historical register excerpt](https://global-industrial-data-awards.ksy2728.chatgpt.site/supplier-verification/?utm_source=github&utm_medium=readme&utm_campaign=gid62) before running a paid query. Compare the legal name, registry ID and TED notice link for free. Connecting the MCP server does not run a paid Actor.

### Step 2 — only after the buyer approves a paid call

Use the [specific specialty Actor connection](mcp.specialties.example.json) if you want those two Actor tools, plus run and dataset readers. You must authenticate via your own Apify account. Check that your tool exposes a separate platform cost cap; if it does not, use the Apify Console or [capped-run connection](mcp.capped-run.example.json). The latter is a generic Apify tool, not a host-enforced product allowlist; restrict your agent to the two specified names and review permissions. In the MCP client, disable automatic tool calls and require consent.

The following **request templates are not executed when downloaded**. Only after separate buyer authorization for the requested paid call, inspect the authenticated `call-actor` schema, verify the current price and input schema, and send the arguments for **one** run. The examples set a $0.005 result-event limit, a separate $0.01 platform run cap in `callOptions.maxTotalChargeUsd`, and the optional `expectedPlatformCapUsd` diagnostic. If the platform cap does not match, the Actor must stop before delivering/charging rows. The diagnostic does not set the actual platform cap. Do not retry or repeat automatically.

- [One Polish transformer relationship](transformer-one.capped.json): filters CPV prefix 3117, asks for one of 10 locally matched groups (37 historical source records).
- [One Polish medium-voltage cable portfolio](cable-one.capped.json): filters CPV prefix 31321220, asks for one of 3 locally matched groups (9 historical source records).

The current event price is $0.005 per delivered analytical result, which can group multiple source contracts. Separate post-run storage costs may apply; $0.01 is not a guarantee of all account-level charges. Verify the actual run and read only its own default dataset. Use the source links to distinguish contracts, notices, original currency and reported tender amounts. Historical content only. Do not paste credentials into prompts. This is configuration and schema validation, not evidence of a newly executed paid test.

Official documentation: [Apify MCP server](https://docs.apify.com/mcp), [Apify Store](https://docs.apify.com/actors/store).

## Which suppliers won transformer contracts in Europe?

[Compare Poland, Finland and Norway for free](https://global-industrial-data-awards.ksy2728.chatgpt.site/transformer-suppliers/?utm_source=github&utm_medium=readme&utm_campaign=transformers). The December 2026 sample contains 34 contract records from 24 TED notices tagged CPV 31170000. Poland has 26 records and 13 suppliers, Finland has seven records and three suppliers, and Norway has one record and one supplier. A notice can cover other equipment.

**Try one result.** Choose a country, copy the input and open Apify. Replace the example in the JSON editor and review the price before starting. The one-row input caps result charges at US$0.005. Separate platform costs may apply. [Download the free counts and inputs](https://global-industrial-data-awards.ksy2728.chatgpt.site/transformer-suppliers/coverage.json).

The Fingrid example below uses a broader code and falls outside these 34 records.

**Free preview · Finnish power transformers**

Fingrid Oyj selected Hitachi Energy Finland Oy. The reported tender value was **EUR 51,282,000**. This figure does not establish how much the buyer paid. [Check the original TED notice, section 6.1.2](https://ted.europa.eu/et/notice/294096-2026/pdf#page=4) without an Apify account or a paid call.

The [Finnish energy query](finland-three.json) matches 82 contracts in the December 2026 snapshot. This award ranks first by EUR tender value. The paid query returns up to three rows for comparison. [Open the Actor on Apify](https://apify.com/jurisdictional_coquina/eu-contract-awards-supplier-database) to review pricing before running it.

Source: European Union, Publications Office of the European Union, TED notice 294096-2026. This summary selects award facts and reformats the amount.

## Choose a query

| Procurement question | Example | Result event budget |
| --- | --- | ---: |
| Who won a Polish heavy-industry award? | [One supplier](#get-one-supplier-with-a-source) | USD 0.005 |
| Which Finnish energy contracts rank highest by EUR value in this sample? | [Three contracts](#compare-finnish-energy-contracts) | USD 0.015 |
| Can I trace a Norwegian buyer to a supplier? | [One award](#trace-a-norwegian-buyer-to-a-supplier) | USD 0.005 |

For live tenders or comprehensive spending totals, skip the paid call and search [TED](https://ted.europa.eu/) directly. [Reuse past results](#reuse-an-existing-result-without-another-actor-call) without running the Actor again.

Find a selected supplier, the public buyer and the reported tender value. Follow the TED link to check the award. This repository contains examples for paid Global Industrial Data Actors hosted on Apify. It contains no contract database and runs nothing on installation.

[Browse the contracts on Apify](https://apify.com/jurisdictional_coquina/eu-contract-awards-supplier-database) · [Connect your AI agent](https://apify.com/jurisdictional_coquina/eu-contract-awards-supplier-database/api/mcp) · [Inspect the input fields](https://apify.com/jurisdictional_coquina/eu-contract-awards-supplier-database/input-schema)

Global Industrial Data | December 2026

Research suppliers using a fixed selection of 1,008 contracts in 600 TED notices published 21 November 2024 through 18 December 2026. Buyer coverage is Poland (808), Finland (120) and Norway (80). This sample covers historical awards only. It contains just one marine contract and cannot estimate maritime market size.

## Connect via Apify MCP

Use this HTTP endpoint in an OAuth-compatible MCP client or merge [the JSON example](mcp.example.json) into your client settings. Apify operates the server. Review client permissions before connecting.

```text
https://mcp.apify.com/?tools=jurisdictional_coquina/eu-contract-awards-supplier-database,get-actor-run,get-dataset-items
```

| Example input | Maximum contracts | Result event budget |
| --- | ---: | ---: |
| [Polish heavy industry](poland-one.json) | 1 | USD 0.005 |
| [Finnish energy, ranked by EUR value](finland-three.json) | 3 | USD 0.015 |

## Get one supplier with a source

1. Open the MCP link above and sign in to Apify through your MCP client using OAuth. For clients with an mcpServers configuration, merge the entry from mcp.example.json into your configuration. The example requests the awards Actor and two tools to check its run and read its results. Only read the run and dataset created for your request. Do not paste credentials into prompts.
2. Check the current price before approving a run. At USD 0.005 per returned contract, the first example allows one result event. Check platform costs separately. Alternatively paste the JSON into the Actor's Input tab.
3. Copy this prompt into your connected client.

> Use only jurisdictional_coquina/eu-contract-awards-supplier-database (Actor ID c4uPWClvyTcGtT7EG). Run once with {"country": "POL", "sector": "HEAVY_INDUSTRY", "limit": 1, "maxEventSpendUsd": 0.005}. Use the returned rows or read that run's default dataset after success. Show buyer, selected supplier, reported tender value, original currency, registration references and TED source URL. Mark missing fields unknown. If empty or failed, stop without retrying. Do not run another page.

## Compare Finnish energy contracts

> Use only jurisdictional_coquina/eu-contract-awards-supplier-database. Run once with {"country": "FIN", "sector": "ENERGY_POWER", "currency": "EUR", "sort": "amountDesc", "limit": 3, "maxEventSpendUsd": 0.015}. Use the returned rows or read that run's default dataset after success. Rank up to three contracts by reported EUR tender value within this sample. Include buyer, selected supplier, contract ID and a TED link for each. Do not infer payments or repeat the call.

Three returned contracts cost USD 0.015 in result events. A notice can cover multiple contracts. Use notice_id and contract_id together. Before repeating any call, reconcile the dataset and RECEIPT in the run key-value store. Repeated calls can charge again.

## Source checks

Compare each reported amount to the original TED notice. Preserve the source URL, registry scheme, country and attribution notes. Review registry_terms_urls before redistribution. See the [source notices and reuse terms](https://apify.com/jurisdictional_coquina/eu-contract-awards-supplier-database#sources-and-reuse) for the Publications Office of the EU, Polish Ministry of Justice KRS, Finnish PRH and Norway's Brønnøysund Register Centre. No source agency endorses these classifications.


## Trace a Norwegian buyer to a supplier

Use this prompt after connecting. The one-result event budget is USD 0.005 at the stated price. Check the current price and any separate platform costs first.

> Run jurisdictional_coquina/eu-contract-awards-supplier-database once with {"country":"NOR","limit":1,"maxEventSpendUsd":0.005}. Read only that run's results. For one returned award, show the buyer, selected supplier, each available registration reference, amount and currency, notice_id, contract_id and TED URL. If you can open the public notice, compare the parties and amount for that contract. Label each field matched, conflicting or unverified. If the source is unavailable, say so. Never treat an award value as payment. Stop on an error or empty result. Do not retry.

## Reuse an existing result without another Actor call

> Work only from the award rows already in this conversation. Make a supplier comparison table with one row per (notice_id, contract_id). Flag inconsistent duplicates and missing references. Keep different currencies separate. Cite the original TED links. Do not call any tools.

## EU procurement research with MCP

[Connect Gemini CLI, OpenCode, VS Code, Codex CLI or Claude Code](https://global-industrial-data-awards.ksy2728.chatgpt.site/agent/#clients). Review the Apify permissions and confirm a spending limit before fetching awards.

[Check CPV coverage](https://global-industrial-data-awards.ksy2728.chatgpt.site/cpv-coverage/) or [browse industrial sectors](https://global-industrial-data-awards.ksy2728.chatgpt.site/industries/) before a paid request. The public sample covers 1,008 records from Poland, Finland and Norway. Multiple CPV codes can describe the same contract. Use the notice and contract IDs to identify rows and check revisions before adding values.
