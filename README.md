# Business Data: Open Data, Crypto & Startups

Hosted remote MCP server with 20 read-only tools for public business data. It reads government open-data portals, crypto market and Bitcoin chain data, Bank of Canada rates, startup launches and SourceForge software listings through our own Apify Actors. No source account, login or API key is needed.

Server page: https://mcpize.com/mcp/business-open-data-crypto

## Connect

Any MCP client that supports Streamable HTTP can use the endpoint:

```json
{
  "mcpServers": {
    "business-open-data-crypto": {
      "type": "http",
      "url": "https://business-open-data-crypto.mcpize.run/mcp",
      "headers": { "Authorization": "Bearer <your-mcpize-api-key>" }
    }
  }
}
```

Get a free MCPize key on the server page (Free 50 calls/month, Pro $9 for 4,285 calls, Business $29 for 13,809 calls). Keyless x402 pay-per-call is also available at $0.01 USDC on Base per tool call: a call without an API key returns an HTTP 402 payment challenge.

Gemini CLI users can also install the extension:

```
gemini extensions install https://github.com/benthepythondev00/business-open-data-crypto
```

## Tools

- Crypto: `get_crypto_fear_greed_now`, `get_crypto_fear_greed_history` (1-50 days, default 30, newest first; fields: value, value_classification, timestamp, time_until_update, source, scraped_at), `get_binance_ticker`, `get_bitstamp_ticker`, `get_blockchain_tickers` (Blockchain.com fiat ticker currency codes for 14 currencies in one row; not prices).
- Bitcoin chain: `get_bitcoin_network_stats`, `get_blockchair_bitcoin_stats`, `get_bitcoin_chain_tip`, `get_latest_bitcoin_blocks` (up to 10 blocks).
- Rates: `get_bank_of_canada_series` (FXUSDCAD, FXEURCAD, FXGBPCAD and other Valet series).
- Open data search: `search_arcgis_hub_datasets`, `search_australia_open_data`.
- Open data catalogues: `list_australia_data_gov_packages`, `list_austin_datasets`, `list_buffalo_datasets`, `list_berlin_datasets`, `list_brussels_datasets` (each takes `title_filter`).
- Startups: `list_betalist_startups`, `list_betapage_products`.
- Software directories: `search_sourceforge_software` (SourceForge B2B software and open-source directory pages: title, vendor, category, rating, reviewCount, url, description; up to 3 page links and 50 rows per call).

## Example prompts

- "What is the Crypto Fear & Greed Index today, and how did it move over the last 30 days?"
- "Find open datasets about bushfires on data.gov.au."
- "Give me the last 5 EUR to CAD rates from the Bank of Canada."
- "Which AI startups launched on BetaList this week?"
- "Find CRM software listed on SourceForge with vendor, rating and review count."
- "What fiat currency codes does the Blockchain.com ticker feed include?"

## Limits

At most 50 records per call (10 for Bitcoin blocks); the SourceForge and startup tools take up to 3 page links per call. The catalogue tools filter by title, not full text; use the two search tools for keyword search. Every tool call counts as one MCPize call or one x402 payment.

Independent server by benthepythondev. Not affiliated with or endorsed by the sites it reads. The same data is available through Apify Actors: https://apify.com/benthepythondev
