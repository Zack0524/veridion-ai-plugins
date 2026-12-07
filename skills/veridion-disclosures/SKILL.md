---
name: veridion-disclosures
description: Look up U.S. government disclosures with government receipts: congressional and executive-branch (OGE) trades, SEC Form 4 insider transactions, Form 13F holdings, federal lobbying filings and USDC reserve-fund reports. Use when the user asks what a member of Congress, an executive-branch official or a company insider bought or sold, what an institution holds, who lobbied on an issue, or asks for a filing's receipt.
---

# Veridion disclosures

1. Resolve the filer first with `list_members` when the user gives a member's or official's name.
2. Pick the tool for the dataset:
   - `search_disclosures` for Congress and the executive branch;
   - `list_insiders` for SEC Form 4;
   - `list_institutional_holdings` for Form 13F;
   - `list_lobbying` for LDA filings;
   - `list_stablecoin_reserves` for USDC reserve reports.

   Use the narrowest filters you have (filer, ticker, date range).
3. For one filing's observed versions, including amendments, use `get_disclosure_history`. To check that a row still matches its source, use `verify_source_receipt`.
4. Answer only from returned rows, and give the receipt link for each row.
5. If nothing is returned, say that no served rows matched. That is not proof that no filing exists. `get_status` reports source freshness, and `get_coverage` reports measured counts.
