# Changelog

All notable changes to the CoinPaprika MCP Server will be documented in this file.

## [Unreleased]

### Added
- **Codex setup in the README**: the hosted server, the plugin and your own API key.

## [1.5.0] - 2026-12-08

### Removed

- **`getPeopleById`.** The CoinPaprika API no longer serves `/v1/people/{id}`: it answers 404 for every person id, so the tool could only fail. The hosted server removed it in 1.8.0 on the same day. `resolveId` no longer accepts `type: "people"`, since the id it returned only fed that tool. `search` still returns people when the API has them. 29 tools remain.

### Changed

- **The README's hosted-server note** says the hosted server has 30 tools: the 29 here plus the optional `submitFeedback` (removed in 1.8.0, back in 1.9.0).
- **`GEMINI.md`**: `rationale` is optional on the hosted server since 1.8.0.
- **`server.json` follows the hosted server to 1.9.0.**

## [1.4.3] - 2026-10-28

### Fixed

- **`keyInfo` said it needed a Pro plan.** `/key/info` answers on every paid plan from Starter up, so the tool description, the error hint and the README now say Starter or higher.

## [1.4.2] - 2026-10-21

### Security

- **Ids are checked against the characters real ids use.** 1.4.1 refused a short list of bad characters, so an id such as `..;`, `.. ` or a Unicode look-alike of `.` or `/` still reached the API, and whether it then meant `..` depended on how each server in front of the API parsed it. `exchangeId`, `tagId`, `personId` and `platformId` must now match `[a-z0-9-]`, and `contractAddress` `[A-Za-z0-9._~:-]` and not only dots (EVM, Solana, Sui and Aptos type tags such as `0x2::sui::SUI`, dotted NEAR and Hedera ids, TON addresses). Every path segment is checked against the same alphabet, and only the routes the tools call are sent. Anything else is refused with "Invalid identifier" before a request is made.
- **Redirects from the API are no longer followed blindly.** fetch followed them by default, repeating the request with your key without the path check seeing the new URL. A redirect is now followed only on the same host and base path, to the same route as the original request, and at most three times; anything else returns `CP502_REDIRECT_REFUSED`.
- **`keyInfo` passes only named fields to the model.** It returned the whole `/key/info` answer. It now returns `plan`, `plan_status`, `plan_started_at` and the `usage` message and monthly `requests_made` / `requests_left` counters, and drops every other field, including `portal_url`, and any value that contains the key.

## [1.4.1] - 2026-10-21

### Security

- **An id could change which API path a tool called.** Ids go into the request path through `encodeURIComponent`, which leaves `.` and `..` as they are, so an id of `..` moved the request, with your API key on it, to a different path. Every request now has its path checked before it is sent: a path that changes when parsed, or a segment that decodes to `.` or `..` or holds `/`, `\` or `%`, is refused with "Invalid identifier". No real coin, exchange, tag, person, platform or contract id is affected.

## [1.4.0] - 2026-08-19

### Fixed

- **The free-tier quota was stated as "10,000 requests per day". It is 20,000 calls per month.** Verified against the live plan table at https://coinpaprika.com/api/pricing/. The wrong figure appeared in the 429 error message, in `getCapabilities.rate_limits`, in the `CP429_RATE_LIMIT` error-code text and in the README.
- **`meta.rate_limit` claimed a real remaining balance it could not know.** It counted only calls made by this process since start and compared them against the invented 10,000 daily ceiling, so `remaining` and `percentage_used` were wrong for anyone who had used the API elsewhere. Replaced with `meta.quota`, which states the monthly free-tier allowance, the count for this process, and says plainly that it is process-local.
- README coin and exchange counts: "8,000+ coins" and "200+ exchanges" are now "12,000+ cryptocurrencies" and "350+ exchanges".
- README Smithery link and install command pointed at `@coinpaprika/coinpaprika-mcp`, which 404s. The live listing is `coinpaprika/coinpaprika`.
- README said the hosted server has "same 30 tools". A live `tools/list` against `mcp.coinpaprika.com` returns 31: the 30 here plus `submitFeedback`.

### Removed

- **`meta.rate_limit`.** It reported `limit`, `remaining` and `percentage_used` against a
  ceiling that does not exist, counting only this process's own calls. Read `meta.quota`
  instead: it states the monthly free-tier allowance and says plainly that its count is
  process-local rather than your real balance.

## [1.3.3] - 2026-07-29

### Changed

- Version bump only. No functional, parameter, or API changes since 1.3.2 (re-release under a fresh version).

## [1.3.2] - 2026-07-29

### Changed

- **Sharpened 12 tool descriptions that were the lowest on tool-definition quality.** Each now enumerates every enum value (e.g. `resolveId` type: coin/exchange/people/tags), states each parameter's default and range, describes the returned shape and no-match behavior, and names the sibling tool to use instead. Fixed a description-vs-schema contradiction in `resolveId` (it claimed a single canonical id while exposing a `limit` of up to 250; it now correctly describes a ranked candidate list). No behavior, parameter, or output change.

## [1.3.1] - 2026-07-29

### Changed

- **Registered tool descriptions now carry the full intent-first text.** The 1.3.0 rewrite reached the `getCapabilities` manifest and the hosted worker, but the actual `server.tool()` registrations still shipped two-word stubs (`"Exchange details"`, `"Tag details"`), which is what MCP clients and catalogs read from `tools/list`. All 29 data-tool descriptions were rewritten to state the action and return value, give usage guidance and sibling alternatives, disclose that every tool is read-only and note plan requirements for paid-tier tools, and add parameter intent beyond the schema. No behavior, parameter, or output change.

## [1.3.0] - 2026-07-27

### Changed

- **Intent-first tool descriptions.** Every tool description was rewritten so agents select the right tool from the description alone, each leading with what the tool returns plus `Use when asked '...'` cues (e.g. `getTickers` vs `getCoinById` vs `getContracts`). Matches the descriptions now served by the hosted worker at `mcp.coinpaprika.com`, so hosted and self-host read identically.
- `getCapabilities` description aligned with the hosted worker (onboarding-first wording; clarifies it describes the MCP server itself, not crypto data).

### Added

- `server.json` manifest for publication to the official MCP Registry (`registry.modelcontextprotocol.io`).

## [1.1.1] - 2026-05-05

### Fixed
- **Authorization header format** — now sends `Authorization: <key>` (bare) instead of `Authorization: Bearer <key>`. The `Bearer` prefix was rejected by the api-pro Cloudflare WAF with HTTP 403, which silently broke every authenticated request from this MCP server.
- **Base URL routing** — when `COINPAPRIKA_API_KEY` is set, requests now route through `https://api-pro.coinpaprika.com/v1` instead of the free base. Six paid-tier tools (`getCoinOHLCVHistorical`, `getTickersHistoricalById`, `getHistoricalTickerByContract`, `getMappings`, `getChangelogIDs`, `keyInfo`) were unreachable in 1.1.0 because the free base rejected them with HTTP 402.

Combined, these two bugs meant that `@coinpaprika/mcp@1.1.0` could not authenticate against the paid API at all. Upgrading to `1.1.1` is required for any user with a `COINPAPRIKA_API_KEY` set.

## [1.1.0] - 2026-04-02

### Added
- Dockerfile for containerized deployment
- Smoke test suite (`npm test`) verifying server initialization, tool listing, and live API calls
- Test script for CI/CD integration

### Changed
- Bumped version to 1.1.0
- Updated HOSTED-MCP-SPEC.md to reflect hosted/self-hosted tool parity

### Fixed
- Hosted MCP server at mcp.coinpaprika.com now exposes `getCapabilities` tool (was missing, only available in self-hosted). Both versions now have 30 identical tools.

## [1.0.0] - 2026-03-19

### Added

- Initial release with 30 CoinPaprika MCP tools
- **Discovery & System**: `status`, `getGlobal`, `getCapabilities`
- **Coins**: `getCoins`, `getCoinById`, `getCoinEvents`, `getCoinExchanges`, `getCoinMarkets`
- **Tickers & Prices**: `getTickers`, `getTickersById`, `getCoinOHLCVLatest`, `getCoinOHLCVToday`, `priceConverter`
- **Exchanges**: `getExchanges`, `getExchangeByID`, `getExchangeMarkets`
- **Tags & People**: `getTags`, `getTagById`, `getPeopleById`
- **Contracts**: `getPlatforms`, `getContracts`, `getTickerByContract`
- **Search**: `search`, `resolveId`
- **Paid-tier**: `getCoinOHLCVHistorical`, `getTickersHistoricalById`, `getHistoricalTickerByContract`, `getChangelogIDs`, `keyInfo`, `getMappings`
- Structured error handling with error codes (`CP400_*`, `CP402_*`, `CP403_*`, `CP404_*`, `CP429_*`, `CP500_*`)
- Response metadata with rate limit info, response time, and timestamps
- Optional API key support via `COINPAPRIKA_API_KEY` environment variable for paid-tier features
- `getCapabilities` tool with workflow patterns, validation rules, and best practices
- Hosted MCP alternative documentation at [mcp.coinpaprika.com](https://mcp.coinpaprika.com)

### Notes

- Matches the hosted MCP server at `mcp.coinpaprika.com` — same tools, same schemas, same error handling
- Free-tier endpoints work without any API key
- Paid-tier endpoints require `COINPAPRIKA_API_KEY` to be set
- All responses include rate limit metadata
