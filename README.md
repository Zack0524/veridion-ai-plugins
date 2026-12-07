# Veridion Markets for AI tools

Receipt-linked U.S. government disclosures for your AI tools:
- congressional STOCK Act trades (House and Senate);
- the President's OGE filings;
- SEC Form 4 insider transactions;
- Form 13F institutional holdings;
- federal lobbying (LDA.gov);
- the Circle Reserve Fund's monthly reports behind USDC.

Every row links to the government document it came from. The server is read-only, and the free tier needs no key.

MCP server: `https://www.veridionmarkets.com/api/mcp` (streamable HTTP)

## Cursor

Add the server in `.cursor/mcp.json`:

```json
{ "mcpServers": { "veridion": { "url": "https://www.veridionmarkets.com/api/mcp" } } }
```

## Gemini CLI

```bash
gemini extensions install https://github.com/Zack0524/veridion-ai-plugins
```

## Tools

- `search_disclosures`: receipt-linked congressional and executive-branch rows, with point-in-time history.
- `get_disclosure_history`: observed versions of one filing, amendments included.
- `list_members`: resolves filers.
- `list_insiders`: SEC Form 4 transaction lines with EDGAR receipts.
- `list_institutional_holdings`: Form 13F positions with SEC receipts.
- `list_lobbying`: Lobbying Disclosure Act filings with LDA.gov receipts.
- `list_stablecoin_reserves`: monthly SEC reports of the Circle Reserve Fund (USDC), every holding as filed.
- `verify_source_receipt`: recomputes a disclosure's content hash against its source.
- `get_coverage`: measured counts.
- `get_status`: source state.

The server's `tools/list` response is the authority on what it exposes.

## Limits

Free, no key: filings from the last 30 days; 25 rows a request, 60 requests an hour and 1,000 rows a day. Attribution is required.

Developer keys ($99.99 a month) extend that to 12 months of filings. See https://www.veridionmarkets.com/data-api.

## Example prompts

- Show the five most recent House stock disclosures, with the filing receipt for each.
- What did [member name] disclose in the last 30 days? Include the government document for every transaction.
- List this week's open-market Form 4 buys for [ticker], with the EDGAR receipt for each.
- What is the current status of each Veridion source?

An empty answer means no served rows matched. It is not proof that no filing exists.

Docs: https://www.veridionmarkets.com/data-api · Terms: https://www.veridionmarkets.com/data-api/license
