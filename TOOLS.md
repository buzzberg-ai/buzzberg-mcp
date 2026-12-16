# Buzzberg MCP Tools

> Tool changes, including breaking changes, are listed in [CHANGELOG.md](CHANGELOG.md).

## Answer size in MCP clients

Claude, ChatGPT and other MCP clients connected with OAuth, or with an existing
personal key on `/mcp` or the legacy `/sse`, receive compact answers. One answer
holds about 100,000 characters. Tools with a `cursor` argument continue a larger
result on pages: call the same tool again with the returned cursor until
`has_more` is false. Others list fewer rows and say what they left out. An answer that
would still exceed 120,000 characters is not trimmed; it is replaced by a
`requires_narrowing` error with `error_code: response_too_large` that asks for
a narrower request (fewer tickers or IDs, fewer days, one `source_type`, or a
smaller limit). Such a refused request may still count toward an account
allowance. The token budgets described below for individual tools apply to
other clients.

## search_trade_ideas

Search trade ideas from Buzzberg by text, ticker, source, speaker, post kind, confidence, or direction.

Requires one exact ticker/company or one exact registered author; both supplied
filters combine with AND. Other filters only narrow that scope. Publications
are restricted to the latest 90 days. Returns the complete matching result
when it fits the technical response budget: 900,000 estimated tokens and 5,000
grouped ideas by default, like Candidates. Larger results use whole-idea pages
targeting 300,000 estimated tokens; use only the returned cursor to continue.
The legacy `limit` argument is accepted but ignored. There is no 20/50-row cap.

**Account allowance:** 100 distinct tickers and 100 distinct authors per rolling
30 days, shared across keys, connections and clients. Only the entities chosen
as filters count, not every entity in the results. Repeats and continuations
reuse the same slots and refresh last use. A company name and its ticker share
one canonical slot. At the cap, existing entities remain available; a new entity
returns an error with a retry delay. Unknown/ambiguous entities do not count.
General transport frequency limits still apply.

**Inputs:**
- `ticker` (optional, str, default `''`)
- `source_type` (optional, str, default `''`)
- `speaker` (optional, str, default `''`)
- `post_kind` (optional, str, default `''`)
- `min_confidence` (optional, float, default `0.0`)
- `direction` (optional, str, default `''`)
- `days` (optional, int, default `7`)
- `limit` (optional, int, default `20`): legacy compatibility argument, ignored
- `query` (optional, str, default `''`): explicit uppercase ticker symbols are
  exact idea-ticker filters; otherwise terms use bounded OR text search
- `cursor` (optional, str, default `''`): opaque continuation from the preceding
  page; pass it alone, its signed snapshot and original scope are authoritative
- `mentions` (optional, str, default `''`): MCP clients only. Which WATCH/NEUTRAL
  mentions to return in full: empty or `news` returns news-wire publishers in
  full and other mentions as counts; `all` returns every mention; `none` returns
  counts only. `direction=watch` or `neutral` returns them all. Every directional
  idea (long/short/avoid/close/trimmed) is always returned in full.

In MCP clients the answer is one compact text block
(`search_trade_ideas.compact/1`): column names declared once, rows in the text
only, without the structured mirror described below. Continue with
`page.next_cursor` while `page.has_more` is true.

**Example prompt:**
> "Find NVDA trade ideas from research posts in the last 24h. Show ticker, speaker, thesis, direction, confidence, and which ideas deserve a deeper follow-up."

**Returns:** Counts header plus complete compact JSON evidence, also mirrored in
`structuredContent[buzzberg_receipt]` (schema 5.0.0). Includes each idea's saved
thesis (short preferred, full fallback), ticker, author, direction, confidence,
source identifiers and publication time. Text-only clients receive all rows.
`has_more=false` proves completion; otherwise follow `pagination.next_cursor`.
Pre-v5 live cursors require a fresh search; saved older receipts remain readable.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/search_trade_ideas.md](examples/search_trade_ideas.md)

## get_speaker_trade_ideas

Get one author's complete 1/7/15/30-day idea history with full saved theses; 20 new requests per account per rolling 24h.

**Inputs:**
- `speaker_name` (required, str)
- `ticker` (optional, str, default `''`)
- `direction` (optional, str, default `''`)
- `source_type` (optional, str, default `''`)
- `signal` (optional, str, default `'all'`)
- `sort` (optional, str, default `'recent'`)
- `days` (optional, Literal[1, 7, 15, 30], default `30`)
- `include_thesis` (optional, bool, default `True`)
- `cursor` (optional, str, default `''`)

**Example prompt:**
> "Show Serenity's complete Buzzberg ideas from the last 30 days with full saved theses, direction, confidence, source and date. Follow any continuation cursor with the same speaker_name until has_more=false."

**Returns:** JSON text plus structuredContent[buzzberg_receipt] speaker schema 3.0.0; complete author history in the requested window, full saved theses by default, and account-bound continuation only on token-budget overflow.

**Scope:** Read-only, one author, authenticated registered accounts.

Available windows are **1, 7, 15 and 30 days**, default **30**. Windows
60/90/180/365 are reserved for a future paid release and currently refused;
`days=0` is refused. There is no `limit` or `max_per_day` argument.

`include_thesis=True` returns the full saved argument (short fallback only
when full text is missing). False returns the same ideas without argument
text. Ideas with no saved argument remain in both modes.

**Quota:** 20 new requests per rolling 24 hours per account, shared across
OAuth, personal keys and built-in Buzzy. Application errors/refusals do not
spend this quota; a successful empty result does. A repeated new call counts
again. General transport frequency protections still apply.

**Large responses:** Inline when the complete result fits the 900,000 estimated
token budget (serialized UTF-8 bytes / 3); otherwise follow `pagination.next_cursor`
with the same `speaker_name` and no other options. Continuations and replays do
not spend new-request quota. The snapshot expires one hour after the first
request, and replay never extends it. These are response-size estimates, not
an exact tokenizer or a promise about a client's available context.

These restrictions apply only to this command. Other MCP commands retain their
existing contracts. Refresh tool discovery after the update.

**Full example:** [examples/get_speaker_trade_ideas.md](examples/get_speaker_trade_ideas.md)

## get_speaker_ticker_history

Daily history for one speaker's stance on one ticker.

Only publications from the last 90 days of current server time qualify.
Each account has 100 admitted requests per rolling 30 days, shared across
clients and keys, separately from search and detail requests. Repeated, cached
and empty requests count. Unavailable shared quota state refuses the read.

**Inputs:**
- `speaker_name` (required, str)
- `ticker` (required, str)
- `days` (optional, int, default `90`): clamped to 1–90
- `source_type` (optional, str, default `''`)

**Example prompt:**
> "Build a daily chart-style read of Serenity's SIVE stance over the last 90 days. Use daily direction mix, sentiment, confidence, and intraday direction changes."

**Returns:** daily aggregate CSV plus version 2.0.0 structured chronology that preserves intraday direction changes. Individual idea IDs, theses and source links are absent from all response formats.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_speaker_ticker_history.md](examples/get_speaker_ticker_history.md)

## get_recent_idea_candidates

Return every recent candidate in one call, grouped for full-thesis research.

The grouped schema is 5.0.0. The publication interval must fit entirely within the last seven days of current server time. Use exact `1h`, `6h`, `12h`, `24h`, or `1d`; `3d` and `7d` are rejected.

**Inputs:**
- `window` (optional, str, default `'6h'`)
- `cursor` (optional, str, default `''`) — Leave empty on the first call. Only the exact pagination.next_cursor of a response with has_more=true, sent alone.
- `as_of` (optional, str, default `''`)
- `source_type` (optional, str, default `''`)
- `direction` (optional, str, default `''`)
- `delivery` (optional, str, default `'auto'`) — Leave unset. The server returns all candidates in one response; paged is ignored on a first call and only an oversized result pages.
- `limit` (optional, int, default `200`) — Leave unset. Sizes only server-initiated fallback pages (1-200 ticker groups); not an idea count or a scan bound.
- `offset` (optional, int | None, default `None`) — Deprecated; leave unset.
- `mentions` (optional, str, default `''`) — Connector answers only. Empty or none: WATCH/NEUTRAL mentions as counts; news: also news-wire mentions in full; all: every mention. `direction=watch` or `neutral` returns them all.

**Example prompt:**
> "Find the strongest Buzzberg trade ideas from the last 24 hours. Call get_recent_idea_candidates once with window='24h'; do not pass delivery or limit. The server returns all candidates in one response unless an inline limit is exceeded. Read `ticker_group_columns`, `speaker_columns`, `promotion_bias_columns`, `idea_columns`, and every `ticker_group_rows` page. While `has_more=true`, call the tool again with the exact `next_cursor` unchanged. Compare complete theses and their evidence only after the final page; source-specific confidence is intentionally absent from this cross-source result. Then use `get_trade_idea_details` for the finalist idea IDs that need source or duplicate evidence."

**Returns:** typed `structuredContent` (`GroupedRecentIdeasColumnarPage`) with whole-ticker groups, canonical speakers, ready daily directional bias, affiliation evidence, full-thesis idea rows, stored-price context, counts, a fixed snapshot and cursor pagination; `content[].text` is an exact compact-JSON mirror of the same page.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_recent_idea_candidates.md](examples/get_recent_idea_candidates.md)

## get_recent_ideas_summary

Return the complete recent-ideas report in one call (in MCP clients, a large report continues on pages with the final page carrying the context and instruction).

**Inputs:**
- `window` (optional, str, default `'24h'`)
- `cursor` (optional, str, default `''`)
- `as_of` (optional, str, default `''`)
- `source_type` (optional, str, default `''`)
- `direction` (optional, str, default `''`)
- `delivery` (optional, str, default `'auto'`)
- `limit` (optional, int, default `200`)
- `offset` (optional, int | None, default `None`)
- `sections` (optional, list[str] | None, default `None`)
- `sectors` (optional, list[str] | None, default `None`)
- `table_limit` (optional, int, default `10`)
- `detail_limit` (optional, int, default `3`)

**Example prompt:**
> "Summarize Buzzberg ideas from the last 24 hours. Read agent_guide and follow every exact pagination.next_cursor until has_more=false. Use the final summary_context and its complete analysis_instruction for selected tables (all six by default): Alpha Calls, Top Mentions, Mentions Spike, Consensus, First Calls and Shorts. Follow its bounded Alpha thesis review and unique-ticker detail selection; use saved metrics and source links without recounting authors. Request sections=[alpha_calls], sectors=[Information Technology, Crypto], detail_limit=5 for Alpha only with five detailed tickers. table_limit controls rows; detail_limit=0 requests tables only."

**Returns:** typed `structuredContent` (`GroupedRecentIdeasSummaryPage`) with the grouped-v5 metadata and report-scoped full-thesis evidence declared by data_projection, plus globally calculated `summary_context` on inline delivery or the final page. Context 12.0.0/report format 9.0.0 contains effective report_options, selected sections and limits (default six Top-10 tabs/three details), sector-scoped data, final server rankings for every table (ranked like the site's Market Radar), complete display-row evidence, unique-ticker detail selection, saved author metrics, side Call prices, market context, original source links and a full presentation instruction; `content[].text` is an exact compact-JSON mirror of the same page.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_recent_ideas_summary.md](examples/get_recent_ideas_summary.md)

`sections` selects one or more of `alpha_calls`, `top_mentions`, `mentions_spike`,
`consensus`, `first_calls`, and `shorts`. Omit it for all six. Selected sections
always follow that canonical order; one section renders as a single table.
`sectors` filters by reviewed sector names, case-insensitively, with `IT` as an
alias for `Information Technology`. Unknown names return the available menu.
`table_limit` accepts 1–10 rows per table; `detail_limit` accepts 0–table_limit
unique detailed tickers per section. Zero requests tables only.

`limit` controls fallback response-page packing, not table rows. Continue with
the exact cursor alone: the selected filters and limits are pinned to it.
Refresh connector discovery or start a new chat if these four options are absent.

## get_portfolio_summary

Get a complete 24h portfolio update for up to 100 selected tickers.

**Inputs:**
- `tickers` (required, list[str])
- `source_type` (optional, str, default `''`)
- `cursor` (optional, str, default `''`): MCP clients only. The exact
  `delivery.next_cursor` of the previous page; repeat the same tickers with it
  and omit `source_type`. Continuations do not count toward the 10-per-day
  portfolio allowance.

**Example prompt:**
> "Give me a daily portfolio update for NVDA, BTC and TSLA. Call get_portfolio_summary with those tickers; read all returned full LONG/SHORT/AVOID theses, author bias, portfolio updates, earnings calls and 13F disclosures; follow analysis_instruction: one table with L/S/A/N, mentions, 30-day daily average and attention growth, a direction legend below, then qualifying tickers with prices, authors and roles, side Call prices, attributed arguments and source links. Include only tickers with report_eligible=true in both the table and details, including event-only tickers."

**Returns:** typed `structuredContent` (`PortfolioSummaryResult`) for up to 100 selected tickers over the last 24h: all full LONG/SHORT/AVOID theses, canonical authors with roles and stored promotion/affiliation bias, portfolio-update events including closes, shared derived earnings-call evidence and new stored 13F disclosures, source links, saved unique-author mention metrics, stored prices and the complete portfolio report instruction (schema 2.1.0, report format 2.0.2), with the fixed English title `Buzzberg Portfolio Update` and one compact `L/S/A/N` column in every language (e.g. `17/0/0/11`), with a direction legend below the table: only tickers with `report_eligible=true` appear in both the table and details, including event-only tickers. Per-source coverage distinguishes unavailable data from no events; source_type filters author ideas/portfolio updates only. Complete reports conditionally offer a daily summary when no equivalent recurring report is already known; scheduling requires user confirmation. Inline delivery is complete or explicitly returns `requires_narrowing` without partial theses; `content[].text` is an exact compact-JSON mirror.

In MCP clients a portfolio larger than one answer arrives on pages split by ticker (`delivery.mode="paged"`, `page_index`, `page_count`, `has_more`, `next_cursor`). A ticker too large for one page is split by author into parts marked `part_index`/`part_count`; join the parts before writing. Collect `ticker_rows` and `earnings_calls` from every page; the context and the report instruction arrive on the last page (`context_on_this_page=true`). A portfolio above the whole-report budget is refused with `requires_narrowing` before any page is stored, as is one whose single author, earnings call or report context cannot fit one page.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_portfolio_summary.md](examples/get_portfolio_summary.md)

## get_earnings_calls_summary

Summarize earnings calls with AI Alpha and bottlenecks by default, or find company mentions.

**Inputs:**
- `window` (optional, str, default `'24h'`)
- `company` (optional, str, default `''`)
- `company_scope` (optional, str, default `'mentioned'`)
- `as_of` (optional, str, default `''`)
- `timezone` (optional, str, default `'UTC'`)
- `cursor` (optional, str, default `''`)

**Example prompt:**
> "Summarize earnings calls over the last 7 days. Call get_earnings_calls_summary(window='7d'); follow analysis_instruction: a Call / Companies mentioned / Context table, AI Alpha and Bottlenecks tables by default, concise theses and Alpha, source links, no IDs or trade labels. For recent NVIDIA mentions use window='30d', company='NVDA'. Follow only next_cursor if needed."

**Default format:** Overview → company-mention table → AI Alpha table → Bottlenecks table → per-call takeaways and Alpha → coverage. No extra prompt keywords are needed. Missing analysis is distinguished from no confirmed AI discussion or constraints.

**Returns:** typed structuredContent (EarningsSummaryResult), identical compact JSON text; stored call summaries, grounded management mentions, separate Alpha, management AI/capex/demand reads and grounded bottlenecks by default, source links and portable report instructions; explicit archive/evidence coverage, company mention or issuer filters, whole-call account-bound continuation at 20 calls per page or the token budget; no transcripts or quotes.

**Limits:** Publication windows must fit entirely within the last 90 days from current server time. Choose 24h/7d/30d/yesterday, at most 30 days per window; `all` is rejected. Every page, repeat, cache hit and empty read counts toward 100 requests per account per rolling 30 days. At most 20 complete calls per page. In MCP clients a page also ends at about 100,000 characters, so a busy window can take more pages, each of which counts. Expired windows and pre-policy cursors are rejected. Quota/backend errors return no evidence; interrupted reports must be labeled incomplete.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_earnings_calls_summary.md](examples/get_earnings_calls_summary.md)


## get_feed_summary

Get a full 24h author-feed report: every author, grouped ticker table, price, bias and thesis details.

**Inputs:**
- `feed_id` (required, int)
- `source_type` (optional, str, default `''`)
- `delivery` (optional, Literal['auto', 'paged'], default `'auto'`)
- `cursor` (optional, str, default `''`)

**Example prompt:**
> "Summarize my followed authors over the last 24h. Find my voice feed with get_my_feeds(feed_type='voice', include_members=False), then call get_feed_summary(feed_id=...) for the full report with every author and ticker listed in report_outline. Show main developments, one author table with publications, ticker symbols grouped by direction and one L/S/A/N count column ordered by directional calls then publications, shared themes and source-grounded watch conditions, direction changes, then every active author's full argument synthesis with separate price, exact author/ticker historical bias, and thesis paragraphs."

**Returns:** typed structuredContent (FeedSummaryResult), identical compact JSON text; private 24h feed evidence, complete full theses and derived research, feed-only author counts and supported changes; inline or immutable account-bound pages, with author-first report instructions on the final page.

**Scope:** Read-only. Private feeds of the authenticated Buzzberg account only.

**Full example:** [examples/get_feed_summary.md](examples/get_feed_summary.md)


## get_my_feeds

Read your saved feeds; filter by ID/name/type and choose full members or names/counts only.

**Inputs:**
- `feed_type` (optional, str, default `''`)
- `limit` (optional, int, default `50`)
- `after_id` (optional, int, default `0`)
- `feed_id` (optional, int | None, default `None`)
- `name` (optional, str, default `''`)
- `include_members` (optional, bool, default `True`)

**Example prompt:**
> "Read my portfolio using get_my_feeds(name='my portfolio', feed_type='ticker') and pass its complete portfolio_tickers to get_portfolio_summary. For a known feed use feed_id; for names/counts only use include_members=False. Clarify multiple matches."

**Returns:** typed `PersonalFeedsResult` (schema 2.0.0), always with a feeds list. Optional feed_id, literal case-insensitive name substring and feed_type filters combine with AND. Default include_members=True returns complete ticker/author/source membership and portfolio_tickers; False returns metadata/counts only, omits member arrays and sets members_included=false. Pass a chosen full portfolio_tickers list directly to get_portfolio_summary. Follow next_after_id while has_more, retaining all filters; page limits count feeds, never members. No account override, shared cache or writes.

**Scope:** Read-only. Private feeds of the authenticated Buzzberg account only.

**Full example:** [examples/get_my_feeds.md](examples/get_my_feeds.md)

## get_trade_idea_details

Return full audit details for selected recent-idea finalists.

**Inputs:**
- `idea_ids` (required, list[int])

**Example prompt:**
> "Retrieve audit details for these finalist Buzzberg idea IDs: [123, 456]. Show each source URL, source identifiers, speaker-role provenance, full thesis, and any grouped near-duplicate evidence."

**Returns:** typed `structuredContent` (`TradeIdeaDetailsBatch`) containing full source identifiers and URLs, speaker-role provenance, thesis text and grouped near-duplicate evidence for up to 50 requested idea IDs; `content[].text` is an exact compact-JSON mirror.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_trade_idea_details.md](examples/get_trade_idea_details.md)

## get_top_speakers

The same Authors leaderboard calculation as the Buzzberg website. The default
return horizon is 30 days, using published numbered calls paired with S&P 500.
`return_horizon` measures how long each call's return is evaluated; the separate
`calls_published` filter selects when calls were published. The minimum is ten
evaluated calls per author. Category choices combine with OR and do not
recalculate Alpha inside the selected subset.

**Inputs:**
- `limit` (optional, int, default `25`): 1–50 rows; larger values are capped at 50
- `return_horizon` (optional, str, default `'30d'`): `7d`, `30d`, `90d`, `180d`, `360d`, or `avg` (weighted 30/90/180)
- `calls_published` (optional, str, default `'all'`): `all`, `ytd`, `30d`, `90d`, or `180d`
- `categories` (optional, list[str]): reviewed website category keys; empty selects all
- `platform` (optional, str, default `'all'`): `all`, `youtube`, `reddit`, `twitter`, or `newsletter`
- `sort` (optional, str, default `'alpha'`): `alpha`, `ret`, `excess`, `calls`, or `win`
- `min_calls` (optional, int, default `10`): at least ten evaluated calls

**Example prompt:**
> "Show Buzzberg's author leaderboard for 90-day returns on calls published in the last 180 days."

**Returns:** MCP `CallToolResult` with a Markdown table for text-only clients and
structured rows for MCP Apps. Columns are rank, author, Alpha, average return,
excess versus S&P 500, win rate and calls; the response includes the snapshot
update date and total author count. Compatible hosts display a table with live
filter controls; each change requests a fresh rating.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_top_speakers.md](examples/get_top_speakers.md)

## get_top_speaker_signals

Fresh trade ideas from the top-N current Buzzberg authors.

**Inputs:**
- `top_n` (optional, int, default `50`)
- `window` (optional, str, default `'7d'`)
- `signal` (optional, str, default `'first_flip'`)
- `direction` (optional, str, default `''`)
- `source_type` (optional, str, default `''`)
- `limit` (optional, int, default `30`)

**Example prompt:**
> "Use `get_top_speaker_signals` for a Buzzberg analysis."

**Returns:** Markdown response from `get_top_speaker_signals`.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_top_speaker_signals.md](examples/get_top_speaker_signals.md)

## get_sentiment

Get one complete ticker sentiment report: average, directions, sources and top speaker samples.

**Inputs:**
- `ticker` (required, str)
- `days` (optional, int, default `30`)
- `source_type` (optional, str, default `''`)

**Example prompt:**
> "Show NVIDIA's sentiment over the last 30 days, including direction/source breakdowns and top speaker samples."

**Returns:** One complete report in Markdown and `structuredContent.buzzberg_receipt`. The compatible average/count envelope now includes versioned `sentiment_details`: direction/source tables, bullish/bearish percentages, watch+neutral count, the same top-ten author samples (raw/adjusted sentiment and mentions), and methodology notes. All calculations remain weighted by mentions. The author table requires two mentions and uses an eight-mention prior; it is a selected sample, not a page. No original source texts or individual ideas are returned.

The period defaults to 30 days and clamps to 1–180 days from now. There is no pagination, dedicated monthly call quota or distinct-ticker quota; shared MCP work limits still apply.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_sentiment.md](examples/get_sentiment.md)

## get_ticker_timeseries

Get daily sentiment, mentions, saved closes and period metrics for charting.

**Inputs:**
- `ticker` (required, str)
- `days` (optional, int, default `90`; 1–365 calendar days)
- `source_type` (optional, str, default `''`)
- `trim_empty_prefix` (optional, bool, default `True`)
- `include_today` (optional, bool, default `True`)

Use `include_today=False` for the last N complete UTC days and
`trim_empty_prefix=False` to retain the entire calendar window.
The default continues to include the current, incomplete day.

**Example prompt:**
> "Chart SIVE mentions, sentiment and price for the last 180 complete days. Show total mentions, the daily average, average sentiment and price change."

**Returns:** A calculated period summary, chart presentation instructions and a
CSV block. Total mentions and daily average use the full requested window;
sentiment is mention-weighted. Price change uses the first and last saved closes
in one currency, with both dates and prices shown. Missing data remains unavailable.
The instruction tells the host to draw a continuous line through known prices
across missing calendar days, while retaining unavailable values in tooltips.
The host controls the chart rendering; this tool does not fetch fresh prices.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_ticker_timeseries.md](examples/get_ticker_timeseries.md)

## get_ticker_rankings

Rank tickers by mention volume or bullish/bearish sentiment.

**Inputs:**
- `mode` (optional, Literal['mentions', 'bullish', 'bearish'], default `'mentions'`)
- `days` (optional, int, default `1`)
- `limit` (optional, int, default `20`)
- `source_type` (optional, str, default `''`)
- `min_mentions` (optional, int | None, default `None`)
- `history` (optional, bool, default `False`)

**Example prompt:**
> "Show the 20 most mentioned tickers over the last 7 days with daily history. Then compare the bullish and bearish rankings for the same period."

**Returns:** Aggregate Markdown ranking by mentions (default), bullish or bearish average sentiment; optional daily CSV for the first 10 tickers. Rolling publication window defaults to 1 day, capped at 365; default 20/max 50 tickers. Omitted/null min_mentions uses 1 for mentions and 3 for bullish/bearish, explicit values clamp to 1-1000. Public-source filters, inverse ETF normalization and former ranking calculations are preserved. No individual ideas/source bodies, pagination or archive offset; shared MCP admission unchanged.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_ticker_rankings.md](examples/get_ticker_rankings.md)

## get_sentiment_divergence

Find tickers where speakers disagree most (high divergence in sentiment).

**Inputs:**
- `days` (optional, int, default `7`)
- `limit` (optional, int, default `10`)
- `min_mentions` (optional, int, default `5`)

**Example prompt:**
> "Use `get_sentiment_divergence` for a Buzzberg analysis."

**Returns:** Markdown response from `get_sentiment_divergence`.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_sentiment_divergence.md](examples/get_sentiment_divergence.md)

## get_speaker_profile

Get an author report by default; use mode='data' for raw data for your own report.

**Inputs:**
- `speaker_name` (required, str)
- `mode` (optional, str, default `'report'`)
- `sections` (optional, list[str] | None, default `None`)
- `days` (optional, int, default `0`)

**Example prompt:**
> "Show aleabitoreddit's author profile as a report with Main Focus, Most Mentions, Winners, Losers and Recent first calls. Use mode='data' only when I request raw structured data to build my own report."

**Returns:** typed structuredContent (SpeakerProfileResult, schema 2.5.0) with selected author sections and a compact JSON text mirror. Default report mode adds one presentation instruction (format 1.4.0); data mode omits it. Statistics is the first tab: 7/30/90/180/360-day numbered-entry calls, mean return, win rate and per-horizon Alpha rank, with per-horizon freshness and no S&P 500 column. After the tables: current market view, evolution of views and theses for the top three Main Focus themes, using dated Lens/public-post evidence; no Persona or Methodology section. Other tabs have at most 15 rows. Most Mentions includes first-call direction, date, price and return alongside compact L/S/A/N counts. Includes stored performance clocks, follower metadata, Coverage Map themes, directional mention rankings and exact lifetime first-call dates/prices.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_speaker_profile.md](examples/get_speaker_profile.md)

`sections` accepts `overview`, `followers`, `statistics`, `main_focus`, `most_mentions`,
`winners`, `losers`, `recent`, `market_view`, `view_history`, `theme_theses`, or `['all']`.
Omitted sections mean a full report
in report mode and overview-only in data mode. Empty/unknown selections fail.
`days=0` means all available history; 1-3650 filters publication dates. First
calls are resolved against lifetime history before this filter. Performance
and follower snapshots expose their own dates; returns are not live quotes.

Statistics always uses lifetime entries and fixed holding horizons, independently
of `days`; it never falls back to old mention returns or requires benchmark coverage.
The three narrative sections follow the tables as text, not extra tabs. Main
themes match the selected-window Main Focus ranking; market view adds a bounded
30-day public-post sample. Date Lens snapshots and disclose missing/clipped evidence.
Schema 2.5.0 adds account admission errors. Refresh cached tool metadata;
use `data` keys for your own presentation. Credibility is no longer returned.

Each authenticated account has 100 requests per rolling 30 days across all
authors, aliases, clients, keys, report/data modes, sections and windows.
Repeats, cache hits, unknown/empty results and later failed reads count; invalid
arguments do not. At the limit, `speaker_profile_monthly_quota_exceeded` includes
`retry_after_seconds`, empty `data` and MCP `isError=true`. Missing shared quota
state refuses reads, including cached profiles. Complete history, IDs, statistics
and archived narratives remain available within this separate allowance.

## compare_speakers

Compare what different speakers say about a ticker. Shows who's bullish vs bearish.

The Alpha columns in this comparison use the legacy mark-to-market evaluation
set; they are not the numbered-call, S&P 500-paired Authors leaderboard score
returned by `get_top_speakers`.

**Inputs:**
- `ticker` (required, str)
- `days` (optional, int, default `30`)
- `source_type` (optional, str, default `''`)

**Example prompt:**
> "Use `compare_speakers` for a Buzzberg analysis."

**Returns:** Markdown response from `compare_speakers`. Speakers are ordered by mention count. In MCP clients the answer lists as many as fit one answer and states how many speakers with that many mentions or fewer it left out; the bull/bear totals still count every speaker. Fewer `days` or one `source_type` lists more of them.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/compare_speakers.md](examples/compare_speakers.md)

## get_tickers_overview

Read a ticker overview, detailed profile or source mention counts.

Select one view per call. `overview` preserves the table for up to 50 normalized symbols: stored price, fixed ingestion-time 24h/7d/30d counts and sentiment/directions over days (default 30, max 90). `details` requires exactly one input ticker and returns identity, lifetime public counts/directions/top five speakers and up to five short previews from ten scanned ideas published within 30 days. `mentions` requires exactly one input ticker and returns only fixed 24h/7d/30d counts by source and ingestion time. Details/mentions reject a non-null days argument; no batch detailed export is available. Prices come only from persisted database bars, never a market-data provider refresh.

**Inputs:**
- `tickers` (required, list[str])
- `days` (optional, int | None, default `None`)
- `source_type` (optional, str, default `''`)
- `view` (optional, Literal['overview', 'details', 'mentions'], default `'overview'`)

**Example prompt:**
> "Compare NVDA and TSM with get_tickers_overview(tickers=['NVDA', 'TSM']). For NVDA only, use view='details' for its card or view='mentions' for source counts. Omit days in those two single-ticker views."

**Returns:** Markdown response from `get_tickers_overview`.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_tickers_overview.md](examples/get_tickers_overview.md)

## search_content

Find latest public materials or search their titles with one command.

Empty/whitespace query returns latest public title previews, source, date and links. Omitted/null days retains latest selection without an age cutoff; supplied days narrows it to 1–365. Nonempty query preserves literal title search (minimum two characters), default 30 days. Both modes return at most 30 items (default 10), never bodies or transcripts. No archive anchor, cursor or offset.

**Inputs:**
- `query` (optional, str, default `''`)
- `limit` (optional, int, default `10`)
- `days` (optional, int | None, default `None`)
- `source_type` (optional, str, default `''`)

**Example prompt:**
> "List the latest public titles with search_content(), or search for robotaxi with query=robotaxi. Show source type, date, and why each item may be worth reading."

**Returns:** Markdown response from `search_content`.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/search_content.md](examples/search_content.md)

## search_youtube_research

Search derived YouTube notes or read a focused report for one ticker.

Nonempty query selects semantic/lexical derived-note search, optionally filtered by ticker. Ticker without query selects the focused ticker report with alias resolution, grouped bullish/bearish/context/position evidence and ticker-scoped Source Notes. Both empty is refused. Both modes cap days at seven and notes at twenty (defaults 7/10). The focused report retains up to six extracted ideas per note and twelve bullets per direction group; twenty notes does not mean twenty ideas. Neither returns raw transcripts or archive pagination.

**Inputs:**
- `query` (optional, str, default `''`)
- `days` (optional, int, default `7`)
- `limit` (optional, int, default `10`)
- `ticker` (optional, str, default `''`)

**Example prompt:**
> "Search derived YouTube research for AI power with query='AI power'. For a focused NVDA report, use only ticker='NVDA' without query. Both modes use at most seven days and twenty notes; never request raw transcripts."

**Returns:** Markdown response from `search_youtube_research`.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/search_youtube_research.md](examples/search_youtube_research.md)

## get_youtube_market_tldr

Summarize the derived YouTube research-note index for the last 1-7 days.

**Inputs:**
- `days` (optional, int, default `7`)
- `limit` (optional, int, default `50`)

**Example prompt:**
> "Use `get_youtube_market_tldr` for a Buzzberg analysis."

**Returns:** Markdown response from `get_youtube_market_tldr`.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_youtube_market_tldr.md](examples/get_youtube_market_tldr.md)

## get_ticker_deep_dive

One-call ticker research with 24h metrics, charts, fundamentals, 13F ownership and linked bull/bear evidence.

**Inputs:**
- `ticker` (required, str)
- `mode` (optional, str, default `'report'`)

**Example prompt:**
> "Deep dive MU using get_ticker_deep_dive(ticker='MU'). Follow analysis_instruction: simple business description, 24h sentiment/authors/mentions vs 30d average, price/sentiment/mentions charts, sourced bull/bear arguments, business numbers, dated 13F ownership and key voices. One call; YTD only when supplied; no filled-in missing scores."

**Returns:** identical compact JSON text and structuredContent: saved evidence, 24h metrics, 30 daily price/sentiment/mentions rows, optional YTD, sourced business numbers, 180d leaders and first recorded LONG metadata; English analysis_instruction in report mode. The same response includes compact own earnings context (180d), up to five other-company earnings calls mentioning the ticker (90d), and up to five latest disclosed tracked 13F holders. At most 30 materials/50 ideas, six derived notes, 90,000 characters; no raw bodies. Context: 30 publication days, 90 when sparse, all history only if at most 30 materials qualify lifetime. 100 combined requests/account/rolling 30d shared with read_ticker_content; no historical as-of or pagination; no server LLM/provider calls.

**Display:** MCP Apps hosts render the built-in price/returns/24h metrics and
three-chart dashboard from this same result. The host writes the English research
underneath. Other hosts use `presentation.header_markdown` and the chart fallback.
Refresh connector discovery to load the new UI metadata. `mode='data'` stays raw.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Display:** MCP Apps hosts render the built-in price/returns/24h metrics and
three-chart dashboard from this same result. The host writes the English research
underneath, including the dated 13F positioning section. Other hosts use
`presentation.header_markdown` and the chart fallback. Refresh connector discovery
after the release. `mode='data'` stays raw.

**Full example:** [examples/get_ticker_deep_dive.md](examples/get_ticker_deep_dive.md)

## read_ticker_content

Read up to 20 ticker materials published in the last 30 days; 100 calls/account/30d.

**Inputs:**
- `ticker` (required, str)
- `source_type` (optional, str, default `''`)
- `days` (optional, int, default `7`)
- `limit` (optional, int, default `10`)
- `verbose` (optional, bool, default `False`)

**Example prompt:**
> "Read recent SIVE content. Use YouTube and Substack TLDRs where available, not raw YouTube text or full articles. Summarize thesis, risks, and sources."

**Returns:** Markdown response from `read_ticker_content`.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/read_ticker_content.md](examples/read_ticker_content.md)

## save_trade_idea

[WRITE] Bookmark a trade idea by its ID.

**Inputs:**
- `idea_id` (required, int)
- `user_email` (optional, str, default `''`): removed; a non-empty value is
  rejected. Ideas are saved to the Buzzberg account signed in on the connection.
- `dry_run` (optional, bool, default `False`)

**Example prompt:**
> "Use `save_trade_idea` for a Buzzberg analysis."

**Returns:** Markdown response from `save_trade_idea`.

**Scope:** WRITE — adds the idea to the saved ideas of the signed-in Buzzberg account (OAuth, or an existing personal key). Never changes or deletes other data. A connection without an account receives an error asking to sign in.

**Full example:** [examples/save_trade_idea.md](examples/save_trade_idea.md)

## get_speaker_lens

Read selected author-lens sections or prepare evidence for an optional question.

One command replaces get_speaker_lens_context. Only speaker is required.
Strict sections: persona, methodology, track_record, skill, recent_ideas,
ticker_history, price. Auto returns the framework, statistics and recent ideas,
adding ticker history/price when a ticker is supplied or inferred. All also
adds the guide. Explicit selectors do not load unselected sections.

Optional question (up to 400 characters) guides the answering client and ticker
inference; the server makes no LLM call. General ideas use recent_days, ticker
ideas/history use history_days; both default/max 90 days. Recent_limit defaults
and caps at 20. Persona/methodology keep their full standalone budgets. Request
fewer sections if a combined response is labelled truncated.

The former two quotas are one allowance, retaining outstanding calls to both
commands. Selected ticker history additionally uses its existing account quota.
No original tweet bodies/transcripts or archived ledger are returned; stored
lens prose can contain quotations. Refresh cached schemas after this migration.

**Inputs:**
- `speaker` (required, str)
- `sections` (optional, str, default `'auto'`)
- `question` (optional, str, default `''`)
- `ticker` (optional, str, default `''`)
- `recent_days` (optional, int, default `90`)
- `recent_limit` (optional, int, default `20`)
- `history_days` (optional, int, default `90`)

**Example prompt:**
> "Explain Gavin Baker's analytical framework using get_speaker_lens(speaker='GavinSBaker', sections='all'). Separate the dated framework, current aggregate statistics and up to 20 recent ideas. Answer in a neutral voice."

**Returns:** Markdown capped at 32,000 characters; strict sections for dated persona/methodology, current Alpha and aggregate track record, generated usage guide, recent extracted ideas, ticker daily aggregates and stored price. Optional question/ticker; auto adds ticker sections when applicable, all adds the guide. At most 20 ideas from the last 90 publication days; no raw tweets/transcripts, idea IDs, archived ledger/theses or pagination. One shared 100-request/account/rolling-30-day allowance, including prior calls to both former lens commands, cache hits and repeats; selected ticker history also spends its own allowance.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_speaker_lens.md](examples/get_speaker_lens.md)

## list_speaker_lenses

List speakers that have an AI lens, ordered by the current live Alpha-rank.

**Inputs:**
- `limit` (optional, int, default `50`)

**Example prompt:**
> "Use `list_speaker_lenses` for a Buzzberg analysis."

**Returns:** Markdown response from `list_speaker_lenses`.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/list_speaker_lenses.md](examples/list_speaker_lenses.md)

## find_site_section

Find where a feature lives in the Buzzberg interface. Read-only, no data is changed.

**Inputs:**
- `query` (required, str)
- `locale` (optional, str, default `'en'`)
- `limit` (optional, int, default `5`)

**Example prompt:**
> "Use `find_site_section` for a Buzzberg analysis."

**Returns:** Markdown response from `find_site_section`.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/find_site_section.md](examples/find_site_section.md)

## get_13f_funds

Show tracked 13F funds, modeled copy returns, SPY comparison and latest report dates.

**Inputs:**
- `period` (optional, str, default `'ytd'`)
- `include_consensus` (optional, bool, default `False`)

**Example prompt:**
> "Show the tracked 13F funds and their YTD copy-portfolio returns versus SPY."

**Returns:** Structured schema 1.0.0 report with period copy returns, SPY, excess percentage points, drawdown and dated holdings; not actual fund returns.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_13f_funds.md](examples/get_13f_funds.md)

## get_13f_holdings

Show a tracked fund's latest disclosed holdings, a past quarter, or its holdings history.

**Inputs:**
- `fund` (required, str)
- `report_date` (optional, str, default `'latest'`)
- `view` (optional, str, default `'holdings'`)
- `ticker` (optional, str, default `''`)
- `limit` (optional, int, default `20`)
- `offset` (optional, int, default `0`)
- `snapshot_version` (optional, str, default `''`)

**Example prompt:**
> "Show Altimeter's latest disclosed holdings, then NVDA weight history with view='history', ticker='NVDA'."

**Returns:** Structured schema 1.0.0 full-book holdings/history with quarter and filing dates, weights, exits, SEC links and snapshot-pinned pagination (default 20/max 100 rows).

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_13f_holdings.md](examples/get_13f_holdings.md)

## get_13f_stock_ownership

Show which tracked 13F managers disclosed a stock, their weights, changes and history.

**Inputs:**
- `ticker` (required, str)
- `quarters` (optional, int, default `1`)
- `limit` (optional, int, default `50`)
- `offset` (optional, int, default `0`)
- `snapshot_version` (optional, str, default `''`)

**Example prompt:**
> "Which tracked 13F managers disclosed NVDA? Show weights, filing dates and exits."

**Returns:** Structured schema 1.0.0 ownership among tracked managers only, full-book matches, 1–12 quarters and snapshot-pinned pagination (default 50/max 100 rows); partial coverage is explicit.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_13f_stock_ownership.md](examples/get_13f_stock_ownership.md)

## get_market_summary

Read a compact hybrid market summary: stored moves, current narratives, fresh X updates and notable research.

**Inputs:**
- `preferred_sources` (optional, list[str] | None, default `None`)
- `preferred_speakers` (optional, list[str] | None, default `None`)
- `preferred_subreddits` (optional, list[str] | None, default `None`)
- `include_reddit` (optional, bool, default `True`)
- `reddit_order` (optional, Literal['score', 'comments'], default `'score'`)

**Example prompt:**
> "Give me a concise market summary: stored prices and percentage moves since opening, separate postmarket moves, themes updated with fresh X posts, worthwhile videos/posts and two substantive Reddit discussions. Prioritize SemiAnalysis, All-In, BG2, Invest Like the Best and FedGuy. Call get_market_summary once and follow analysis_instruction. Keep edition dates/cutoffs and quote-save times internal; omit missing market values. Use a plain title and current market_session for price labels."

**Returns:** Schema 2.0.0 compact hybrid briefing, fresh X evidence, database-only market observations, attributed narratives, current author reputation, selected source recommendations and Reddit discussions, with localized host instructions; one automatic format up to 45KB logical JSON.

**Scope:** Read-only. Public Buzzberg market-intelligence data.

**Full example:** [examples/get_market_summary.md](examples/get_market_summary.md)
