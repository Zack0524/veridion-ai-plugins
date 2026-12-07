# Veridion Markets disclosures

The `veridion` MCP server returns U.S. government disclosure rows:
- congressional (House and Senate);
- executive-branch (OGE);
- SEC Form 4;
- Form 13F holdings;
- federal lobbying (LDA.gov);
- USDC reserve-fund reports.

Each row carries a receipt link to the government document it came from.

Which tool to use:
- `search_disclosures` for congressional and executive transactions.
- `get_disclosure_history` for observed versions of one filing.
- `list_members` to resolve a filer.
- `list_insiders` for Form 4.
- `list_institutional_holdings` for 13F.
- `list_lobbying` for lobbying filings.
- `list_stablecoin_reserves` for USDC reserve reports.
- `verify_source_receipt` to recompute a row's hash.
- `get_coverage` for measured counts.
- `get_status` for source freshness.

How to answer:
- Cite the receipt link for each row you use.
- An empty result means no served rows matched. It is not proof that no filing exists.
- Do not estimate amounts, dates or owners that a row does not contain.
