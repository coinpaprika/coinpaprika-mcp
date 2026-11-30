# CoinPaprika

This extension connects Gemini CLI to the hosted CoinPaprika MCP server at https://mcp.coinpaprika.com/streamable-http. It needs no API key.

- Coins are addressed by CoinPaprika id, such as `btc-bitcoin` or `eth-ethereum`. If you only have a name or symbol, call `search` or `resolveId` first.
- Read tools take a required `rationale` argument: one or two sentences on why you are calling the tool. Do not put personal data in it.
- `getCoinOHLCVHistorical`, `getMappings`, `getChangelogIDs` and `keyInfo` need the user's own paid CoinPaprika plan and return `CP402_PAID_ENDPOINT` without it. The two historical price tools answer without a key for daily points up to a year back and hourly points up to 24 hours back.
- Call `getCapabilities` for the full usage guide.

Docs: https://docs.coinpaprika.com/mcp-introduction. Plans: https://coinpaprika.com/api/pricing/
