# Changelog

## Answers that fit MCP clients - 2026-12-15

- One answer to an MCP client (Claude, ChatGPT and other clients on
  `https://mcp.buzzberg.ai/mcp`) holds about 100,000 characters; larger
  results continue on pages, or list fewer rows and say what they left out. An answer that would exceed 120,000 characters is
  replaced by a `requires_narrowing` error with `error_code: response_too_large`.
- `get_portfolio_summary` adds `cursor`: a larger portfolio arrives on pages
  split by ticker, with the context and instruction on the last page.
  Continuations are free of the 10-per-day portfolio allowance. Schema 2.1.0
  (unchanged) gains the optional paging fields and `part_index`/`part_count`
  for a ticker split by author.
- `search_trade_ideas` and `get_recent_idea_candidates` add `mentions`: MCP
  clients receive every directional idea in full and WATCH/NEUTRAL mentions as
  counts unless `mentions` asks for them (`search_trade_ideas` keeps news-wire
  mentions in full by default).
- `compare_speakers` lists as many speakers as fit one answer and states how
  many with fewer mentions it left out.
- `save_trade_idea` saves to the signed-in Buzzberg account; its error without
  an account now asks to sign in instead of pointing to the retired key page.
- Refresh `tools_manifest.json` and the short descriptions of
  `get_recent_ideas_summary`, `get_top_speaker_signals` and
  `read_ticker_content`.

## Out of beta - 2026-10-17

- The hosted Buzzberg MCP server is no longer labeled beta: README, INSTALL,
  TOOLS, the session guide, security controls and the server instructions drop
  the beta wording. Rate limits and the OAuth connection are unchanged.
- The legacy key-based installer package stays at `0.1.0b7`: new personal
  `bzb_` keys are no longer issued, so it serves existing keys only. README,
  INSTALL and PROMPTS now say so instead of describing a retired **New Key**
  button or offering the key path to new clients.
- Add `server.json` for the official MCP Registry entry `ai.buzzberg/mcp`
  (remote Streamable HTTP endpoint `https://mcp.buzzberg.ai/mcp`).

## One Market Summary - 2026-09-28

- Replace `get_daily_alpha` with `get_market_summary`; one freshness-aware hybrid workflow.
- Remove `mode` and `detail`: compact delivery always includes a fresh-X check, within 45KB logical JSON.
- Schema 2.0.0 returns `MarketSummaryResult` without obsolete mode/detail metadata.
- Rename the prompt to `market_summary_brief` and localize the report title as Market Summary.
- The old tool/prompt names are retired, not aliases. Refresh the connector catalog or start a new chat.
- Daily Alpha publication remains the editorial source; prices, access checks and preferences are preserved.

## Compact hybrid Daily Alpha - 2026-09-28

- Schema 1.2.0 adds automatic coverage-age routing and bounded fresh X updates, including late arrivals.
- Default compact output keeps one current edition plus previous context, three materials and two Reddit discussions within 45KB logical JSON.
- Add `mode=editions` and `detail=full` for comparison. Prices retain their independent DB-only session-return contract.
- Select substantive evidence before author rank; distinguish ticker attention from narrative consensus and expose scan/selection bounds.

## Daily Alpha session returns - 2026-09-28

- Schema 1.1.0 supplies same-session opening, regular price and since-open return, with postmarket changes separate.
- Prevent previous-session returns from being attached to a current quote. Lead with measured moves; do not infer proximity to highs from absolute prices.

## Daily Alpha market TLDR - 2026-09-28

- Lead with a short market TLDR and keep edition dates/cutoffs internal by default.
- Use current market-session data for price labels; a premarket research edition
  no longer instructs the host to label an afternoon report as premarket.
- Align the prompt recipe and example; data sources and tool arguments are unchanged.

## Daily Alpha - 2026-09-28

- Add `get_daily_alpha`: latest two published editions within seven days,
  database-only market context, attributed narratives, source recommendations
  and selected Reddit discussions. No archive access or preference writes.
- Reddit uses 2–3 substantive discussion cards; missing market values and
  quote-save boilerplate are omitted. Stored counters remain available on request.
- The `daily_alpha_brief` prompt uses this one-call workflow. Reconnect to
  refresh a cached tool catalog.

## Ticker Deep Dive format preservation - 2026-09-26

- Report format 2.3.1 preserves the existing section order and length. Earnings
  and 13F remain additional context in the same response; relevant evidence can
  support existing sections without automatic new headings or fund tables.
- Data schema, source limits, native dashboard and one-call behavior are unchanged.

## Ticker Deep Dive earnings and 13F - 2026-09-26

- The same call now includes compact own earnings context, up to five other-company
  calls mentioning the ticker, and up to five latest disclosed tracked 13F holders.
- Dates, issuer identity, weights and source links are preserved; no transcripts,
  full fund books, live-position claims or automatic extra tool calls.
- Schema 1.3.0/report 2.3.0; the total 90,000-character cap and one shared quota
  admission remain unchanged.

## Ticker Deep Dive adaptive history - 2026-09-25

- Up to 30 publications instead of 20, with up to 50 ideas and the existing
  90,000-character response bound.
- Context starts at 30 days, extends to 90 when sparse, and allows all stored
  history only when at most 30 qualifying publications exist for the ticker.
- Older evidence stays dated context. Weekly changes, 24h metrics and 30d charts
  keep their original periods; the report remains one MCP call.

## Ticker Deep Dive native dashboard - 2026-09-24

- MCP Apps hosts render the price, available 7d/30d/YTD returns, 24h metric
  cards and three charts from the original tool result; the host continues with
  the English research below. No extra research call or external UI dependency.
- Text-only hosts retain the ready Markdown header and chart instructions.
- Refresh connector discovery to load the new UI resource metadata.

## Source Text disabled - 2026-09-20

- Removed `get_recent_source_text` from MCP for every source type. Cached
  clients calling its old name receive an unknown-tool error. Refresh the
  connector tool list; the active catalog now has 33 tools.
- Updated examples to use extracted ideas where appropriate. This command
  can be restored in a future reviewed release. Other tools are unchanged.

## 2026-09-16

- Author profile schema 2.4.0/report 1.4.0 adds per-horizon Alpha Rank.
  Statistics columns: Horizon, Calls, Return, Win rate, Rank.
- Require visible selected-button colors with light/dark fallbacks and more
  separation between Main Focus Share and Top 3 tickers.
- Present market views in short paragraphs, lead history with an arrow summary,
  and omit Lens/snapshot plumbing from the user-facing narrative.

## Versioning

Server tool changes, including breaking ones, are documented here.

## Author profile Statistics tab - 2026-09-15

- Schema 2.3.0/report 1.3.0 adds Statistics as the first, initially selected tab.
- Show 7/30/90/180/360-day numbered-entry mean return, win rate and evaluated
  calls, with separate freshness states. No S&P 500 column or old-return fallback.
- Publication windows do not change these lifetime holding horizons.
- Three text sections follow the tables: current market view, evolution of
  views, and theses for the top three Main Focus themes. Use dated Lens and
  bounded public-post evidence, without Persona or Methodology.
- Refresh connector discovery after the server update.

## Earnings AI Alpha and bottlenecks by default - 2026-09-15

- The plain seven-day earnings question now includes AI Alpha and Bottlenecks
  tables, company mentions and per-call Alpha without extra flags or lookups.
- Schema/report 1.1.0 adds saved AI/capex/demand reads, management-grounded
  constraints and explicit available/empty/missing evidence states.
- Tool count remains 34; request arguments and company-history filters are unchanged.

## Standalone earnings summaries - 2026-09-15

- Add `get_earnings_calls_summary` for 24h/7d/30d/yesterday and company mention
  history, with a complete table/theses/Alpha instruction in each result.
- Keep direct company mentions separate from analytical implications. No trade
  IDs, Alpha scores, raw transcripts or quote exports.
- Synchronize the already available `get_feed_summary` in the public catalog.
- Refresh connector discovery after the server update.

## Tool-reference synchronization - 2026-09-10

- Document the deployed `get_recent_ideas_summary` options: `sections`, `sectors`,
  `table_limit` and `detail_limit`, including table-only requests and cursor-pinned
  filters. Summary context is 10.0.0 and report format is 6.0.0.
- Correct the portfolio overview to include event-only tickers and the
  100-ticker limit. Retain the current 30-day author-history contract.
- Reconcile all 32 tool names and parameter signatures against the deployed
  server catalog. This update changes documentation and manifest metadata only.

## Complete recent author history - 2026-09-09

- Breaking: `get_speaker_trade_ideas` now accepts 1/7/15/30 days, default 30.
  Remove `limit` and `max_per_day`; `days=0` and longer windows are refused.
- Full saved theses by default; `include_thesis=false` omits text from the same
  ideas. JSON text and speaker receipt v3 replace the sampled Markdown table.
- 20 new requests per rolling 24 hours per account. Application errors/refusals
  and cursor continuations do not spend new-request quota.
- Complete inline output, with pagination only on token-budget overflow.
  All clients can continue with the same author name and the returned cursor.
- Registered users receive this access now; paid longer history is for later.
  Other MCP tools retain their contracts. Refresh connector tool discovery.

## Standalone price tool retired - 2026-09-09

- Breaking: remove `get_price` from the tool catalog and research workflows.
  Refresh the connector's tool discovery after the server update.
- All MCP price context comes only from persisted database bars. Missing or
  stale bars never trigger Polygon/Massive, Binance, Yahoo, or another provider.
- Ticker and basket overviews include the saved price timestamp. Price history
  remains available through `get_ticker_timeseries` using stored daily closes.

## Compact portfolio direction counts - 2026-09-09

- Portfolio report format 2.0.1 combines LONG/SHORT/AVOID/NEUTRAL counts into
  one `L/S/A/N` column, e.g. `17/0/0/11`, with the direction legend below the
  five-column table. Missing counts remain a dash and real zeroes stay zeroes.
- Schema 2.0.0, saved counts, complete evidence, detailed ticker sections and
  request limits are unchanged.

## Author profile overflow rules and rendered checks - 2026-09-09

- Report format 1.1.5 clarifies translated headings/captions/Focus values,
  directional ranking in Most Mentions, and leaderboard followers as
  Buzzberg-ranked authors following the account on X.
- Shared column widths stay fixed across tabs; narrow tables scroll while
  preserving text size/whole values. Focus can grow and wrap by words.
  Selected tabs have solid contrast; other tabs retain button styling.
- Rendered checks cover all supplied tabs at normal/narrow widths, scrolling,
  clipping, overlaps and column positions. Code/HTML inspection is not visual
  verification. Schema 2.1.0 and data behavior are unchanged.

## Main Focus ticker/count pairing - 2026-09-09

- Report format 1.1.4 keeps each Main Focus ticker and count in one unbroken
  inline "TICKER · count" pair, with normal word spacing inside and compact
  gaps between pairs. Right alignment applies only to standalone numeric
  columns. Schema 2.1.0 and data are unchanged.

## Author profile visual hierarchy and metric labels - 2026-09-09

- Report format 1.1.3 specifies contrasting selected tabs, a shared grid across
  the four ticker tables, compact gaps, consistent price/currency cells and
  aligned Main Focus ticker/count pairs. Tickers and returns carry emphasis.
- Return headers distinguish first-call returns from mean position returns;
  Recent visibly identifies latest first directional calls. Translate labels
  consistently except fixed tab names/direction codes, keep metadata compact
  and place methodology notes below tables or in a disclosure.
- Schema 2.1.0, calculations and the 15-row cap are unchanged.

## Portfolio events and author bias - 2026-09-08

- `get_portfolio_summary` schema/report 2.0.0 adds stored author promotion and
  affiliation bias, portfolio-update posts including closes, derived earnings
  calls and new stored 13F disclosures. Request parameters remain unchanged;
  `source_type` filters author ideas/portfolio updates, while earnings and 13F
  remain included for the selected tickers.
- Report membership now uses `report_eligible`: actionable ideas or new events.
  Hosts must process all event evidence and referenced shared earnings bodies,
  disclose unavailable sources and uncertain filing times, and distinguish
  corporate guidance and changes in portfolio weights from author calls/trades.
- The fixed `Buzzberg Portfolio Update` title, compact `NEUTRAL` column, 100-ticker
  limit and 900,000-token default estimated complete-response budget remain.
  No transcript export, server-side thesis selection or automatic subscription.

## Author profile column order and readability - 2026-09-08

- Report format 1.1.2 places L/S/A/N after Direction in Most Mentions and
  Mentions after Direction in Winners, Losers and Recent, followed by first
  call date, first call price and Return.
- Text matches the surrounding conversation's normal body size, with a larger
  author title, a compact metric grid and metadata grouped into short wrapping
  lines. Schema 2.1.0 and raw data are unchanged.

## Author profile presentation guidance - 2026-09-08

- Report format 1.1.1 separates fixed content from compact financial styling.
  The host chooses widths and spacing to suit the data and screen, and checks
  the actual rendered result when possible without claiming unavailable visual
  verification. Schema 2.1.0, request parameters and table contents are unchanged.

## Compact author profile tables - 2026-09-08

- Report format 1.1.0 uses a single linked author title/header above the tabs
  with no closing recap. Every tab returns at most 15 rows in both modes;
  coverage shares still include classified themes outside the displayed top 15.
- Schema 2.1.0 adds exact lifetime first-call direction/date/price/return to
  Most Mentions and displays its counts in one compact L/S/A/N cell. Missing
  values stay null; neither recent repeats nor later returns replace the first
  call. Request parameters are unchanged.

## Author profile report - 2026-09-08

- `get_speaker_profile` defaults to `mode="report"`: author context and five
  tabs with one short presentation instruction. `mode="data"` returns raw data
  for custom analysis; `sections` selects projections and `days=0` means all
  available history. No new tool name is added.
- Recent includes only lifetime first LONG/SHORT/AVOID calls. First-call date
  and price preserve exact idea identity; unavailable values remain null.
  Coverage shares, directional counts, saved returns and follower metadata
  expose their scope and timestamps. Credibility is removed.
- Breaking beta contract: schema 2.0.0 structuredContent plus JSON text mirror
  replaces the old Markdown profile. Clients must refresh cached tool metadata
  and consume the new data keys. Report format starts at 1.0.0.

## Daily portfolio summary - 2026-09-07

Report format 1.1.0 now shows only tickers with at least one LONG/SHORT/AVOID idea
in the requested 24h scope in both the table and details. Zero-actionable and
unknown tickers remain payload coverage metadata. If none qualify, the report
returns a single portfolio-level message instead of empty tables and blocks.

Follow-up: ticker feeds and portfolio requests now accept 100 distinct symbols;
author feeds accept 100 authors/independent sources, with linked accounts counted
together with their selected author. New read tools `get_my_feeds` and
`get_my_feed` let agents retrieve only their authenticated account's saved feeds
and pass a ticker feed's complete composition into the 24h portfolio summary.
The catalog now has 34 tools. Accountless connections cannot read personal feeds.

- Added `get_portfolio_summary`: complete 24h LONG/SHORT/AVOID thesis evidence
  for up to 50 selected tickers, author roles, saved mention/price context and
  an embedded one-table report instruction. Oversized results explicitly
  require a smaller ticker list; no partial theses are returned.
- Added the missing public catalog entry and example for
  `get_recent_ideas_summary`, distinguishing its market-wide six-tab report
  from the complete selected-ticker portfolio update.

## MCP recent-candidate window scope - 2026-08-29

- `get_recent_idea_candidates` now accepts only `1h`, `6h`, `12h`, `24h`, and
  the equivalent `1d` window. Its default remains `6h`.
- Requests for `3d` or `7d` are rejected before the query runs instead of
  depending on the former 500-row longer-window review ceiling.
- The `best_recent_ideas` prompt exposes the same exact-window set. Longer
  research should use a tool whose scope and filters are designed for it.

## MCP recent-candidate confidence field - 2026-08-29

- `get_recent_idea_candidates` no longer exposes generic `confidence` in its
  grouped cross-source idea rows. Stored source-specific values and other tools
  are unchanged.
- `idea_columns` now contains nine fields: `idea_id`, `published_at`,
  `direction`, `signal`, `entry_price`, `price_change_since_entry_pct`,
  `source`, `post_kind`, and `thesis_full`.
- The shared number combined ingestion signals with different meanings across
  Twitter, YouTube, newsletters, and Reddit, so it could not support a valid
  cross-source comparison.
- Flat v2 `idea_rows` shown by a long-lived client are cached tool metadata, not
  a second server contract. Reconnect or start a new chat to refresh the catalog.

## MCP service contract - 2026-08-10

- `get_recent_idea_candidates` now returns schema v3 grouped by ticker and
  canonical speaker, with complete full theses, stored price context, compact
  365-day history and whole-ticker cursor pagination.
- The temporary `get_recent_ideas_by_ticker` sibling was removed. It represented
  the same user request and made clients choose between competing flat and
  grouped tools.
- The change reduces repeated transport fields and puts all evidence for one
  ticker together; it does not pre-rank ideas, shorten theses or replace the
  calling model with a server-generated summary.
- Clients holding a cached tool schema should reconnect or start a new chat and
  begin a new cursor pass. Flat v2 cursors cannot address grouped v3 pages.

## 0.1.0b7

- Pins Claude Desktop's local bridge to `mcp-remote@0.1.38` instead of executing
  a floating `@latest` package on every launch.
- Forces the bridge to use Streamable HTTP only, preventing fallback attempts
  against the legacy SSE endpoint after reconnects.

## 0.1.0b6

- Security fix: `--dry-run` now redacts Buzzberg keys already present in the
  existing config as well as the new key being proposed.

## 0.1.0b5

- Makes Claude Desktop authentication reliable across macOS and Windows by
  using the supported `X-API-Key:bzb_...` bridge header without spaces.
- Documents that a timeout/disconnect can mean the saved key was revoked and
  should be replaced.

## 0.1.0b4

- Switches Claude Desktop's `mcp-remote` bridge from legacy SSE `/sse` to
  Streamable HTTP `/mcp`, avoiding stale SSE session failures after reconnects
  or server deploys.

## 0.1.0b3

- Simplifies Claude Desktop setup by writing the Bearer key directly in the
  `mcp-remote` header argument instead of using an environment variable. The
  dry-run path still redacts the key.

## 0.1.0b2

- Fixes Claude Desktop setup. Claude Desktop local config expects stdio MCP
  servers, so the installer now writes an `npx mcp-remote` bridge entry instead
  of a direct `url` / `headers` remote-server block.
- Updates Claude Desktop manual setup docs to match the working config.

## 0.1.0b1

- Initial private beta installer package.
- Adds stdlib-only client config writers for Claude Desktop, Claude Code,
  Cursor, Cline, and Continue.dev.
- Adds public SECURITY.md, TOOLS.md, examples, and release workflow skeleton.
