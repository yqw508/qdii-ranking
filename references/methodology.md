# QDII Ranking Methodology

## Data Sources

- Fund universe, current scale, inception, purchase state, holder data, NAV history, and announcement
  index come from the public Eastmoney fund endpoints recorded in the generated JSON.
- Current prospectuses, RMB product summaries, quota notices, and periodic reports use the official
  manager disclosures mirrored by the announcement PDF endpoint. Selection never uses a document
  published after the requested ranking date.
- `contract-benchmarks.json` is the versioned benchmark catalog. It records aliases, market scope,
  region, asset class, style, descriptive target flags, and ordinary/leveraged/inverse/volatility
  structure. Every catalog field is display-only.
- `us-equity-instruments.json` contains official-source classifications used for conservative
  fund-of-funds look-through.
- Nasdaq `XNDX` gross total-return history and SAFE USD/CNY central parity produce the CNY Nasdaq-100
  benchmark used by the US main ranking.

The public endpoints are not guaranteed APIs. A ranking-critical fetch or parse failure stops the run;
the updater never silently drops a required evaluation.

Interrupted HTTP bodies (`IncompleteRead`), remote disconnects and connection errors enter the
existing bounded retry policy for GET, conditional GET and query-only form POST requests: four
attempts by default, with 0.5/1/2-second backoff. Partial bodies are discarded before parsing or
successful cache writes. Exhaustion retains the source URL and original cause and remains blocking
where the source is ranking-critical; conditional 304 revalidation behavior is unchanged.

## Shared Eligibility

1. Keep purchasable OTC RMB A shares and an explicit RMB primary share without C/D markers. Exclude
   RMB C/D, USD, HKD, back-end shares, and standalone ETFs; eligible feeder funds and LOFs remain.
   Limit the universe to QDII fund types and `指数型-海外股票`; ordinary domestic equity, mixed, and
   index funds are outside the candidate pool.
2. Use the newest holder half-year/year-end period whose fund count reaches 95% of the preceding
   complete period. Skip a partially disclosed newer period with a visible warning.
3. Do not impose a fund-scale threshold. Require inception strictly over three years and trailing
   three-year adjusted return of at least 30%. If a complete five-year adjusted return exists, require
   at least 40%. If a complete ten-year adjusted return exists, require at least 80%. A missing long
   window bypasses only its own conditional threshold; an available value must pass.
4. Keep active and passive/index strategies. Exclude bond and commodity strategies.
5. Parse the latest prospectus disclosed on or before the ranking date and keep recognized, composite,
   unrecognized, or unreadable status plus all recognized benchmark components. Benchmark purity,
   identity, market, country/region, asset class, structure, component count, weight, and parse status
   do not control eligibility or list routing.
6. Cross-check the newest eligible RMB product summary. An explicit index or weight conflict, a missing
   document, or unreadable text is reported but does not exclude the fund. Parse the official
   annualized comprehensive fund operating expense from the same RMB summary when available.
7. Apply the configured China, Hong Kong, and pan-Asia geography keywords to US-main routing only.
   A matching fund remains eligible but routes to the global supplement regardless of confirmed US
   exposure. Contract benchmarks never trigger geography routing.
8. Resolve the manager-level direct-sale quota for every otherwise eligible candidate. The published
   direct-sale limit is the personal-investor result; institution-only limits are retained separately
   for display and never replace the personal threshold. Unlimited sale
   qualifies; a known amount must be at least CNY 200. Unknown direct quota is excluded with a warning.
   Agency quota is displayed but does not affect eligibility.

## US Main Ranking

- Read direct US equities from the latest eligible report's country table. For fund-of-funds, classify
  disclosed underlying funds using official sources. Unknown positions contribute zero to the confirmed
  lower bound and their full weight to the possible upper bound; an interval midpoint is never used.
- Index-fund holding rows require an explicit type/operation boundary and an amount/weight pair.
  A report-title plus numbered-page boundary may separate a Chinese fund-name suffix from its prefix.
  Reassemble only a demonstrable legal-name continuation within the same row, excluding headers,
  managers, following holdings and notes. Ambiguous or missing continuations remain parse failures.
  Comma-grouped holding amounts may wrap immediately before a comma; every three-digit group and
  the adjacent explicit weight remain mandatory. Exposure method version 4 rebuilds derived
  exposure results while retaining independent caches.
- Require confirmed US-equity exposure of at least 50% and no configured geography keyword in the fund
  name. A critical report or table parse failure stops the run. Contract benchmark classification does
  not decide list placement.
- Rank by three-year CNY Nasdaq-100 weekly-return correlation descending, then `abs(beta - 1)`, confirmed
  US exposure, institutional holding, three-year return descending, and fund code ascending.

## Global Supplement Ranking

- Accept every remaining eligible strategy whose confirmed US-equity exposure is below 50%, including
  intervals whose possible upper bound crosses 50%. Also accept every eligible fund whose name matches
  a configured US-main geography keyword, even when confirmed exposure is 50% or higher. Display the
  full conservative interval and the routing reason. Do not include candidates already in the US main
  ranking or bond/commodity strategies; the global list has no geography-name exclusion.
- Compute the three-year annualized return from the actual adjusted-NAV start/end dates. Divide it by
  the absolute three-year maximum drawdown. A true zero drawdown stores `null`, displays `∞`, and sorts
  before finite ratios.
- Rank by return/drawdown ratio, three-year return, smaller absolute drawdown, institutional holding,
  scale descending, and fund code ascending.

Each stage scans its complete candidate set before either list is truncated to ten. One list may be
empty or shorter than ten without relaxing thresholds; both lists empty stops publication.

## Performance And Nasdaq Fit

- Use the latest NAV on or before the ranking date and the latest NAV on or before the corresponding
  date one, three, five, or ten years earlier. Build adjusted wealth from consecutive NAVs, cash
  distributions, and explicit source adjustment events. Maximum drawdown is peak-to-trough and stored
  as non-positive. Five- and ten-year returns require a complete window; otherwise they remain `null`
  with the available NAV history start date displayed.
- Convert XNDX to CNY by multiplying each USD index level by the latest USD/CNY central parity on or
  before that date. Neither source may be carried forward more than seven days; future matching is
  forbidden.
- Take the final adjusted fund wealth observation in each ISO week over three years and form returns
  only across adjacent ISO weeks. Require at least 140 paired returns spanning at least 1,000 days.
- Correlation is Pearson correlation, beta is sample covariance divided by benchmark sample variance,
  and tracking error is the sample standard deviation of weekly active returns times `sqrt(52)`.

Only the three-year return and drawdown allow a start-boundary tolerance of at most seven calendar
days, inclusive. First try the complete window. If no NAV exists on or before the target start,
the first NAV may be used only when its date equals inception, inception is strictly more than three
years before the ranking date, and the first NAV is 1-7 days after the target. Missing inception,
an unmatched first NAV, or a larger shortfall retains the blocking history warning. Normal fetches,
conditional 304 responses, and forced full downloads use the same rule after source revalidation.
No NAVs are fabricated and cumulative returns are not extrapolated; the 30% threshold still applies
to the actual return. Annualized return uses the actual elapsed days. One-, five-, and ten-year
windows and Nasdaq fit sample requirements are unchanged. Every affected candidate emits a visible
warning with inception, actual start/end, and shortfall, even if subsequently excluded.

Five- and ten-year returns apply only their conditional eligibility thresholds and do not participate
in ranking. The annualized comprehensive operating expense is display-only and is not an application
or redemption fee. Adjusted NAV returns already reflect fund operating expenses, so the displayed
expense is never subtracted again.

## Quota Precedence

Process relevant manager notices chronologically and apply transitions effective on or before the
ranking date. A later transition overrides an earlier one for the same channel.

- A direct-sale amount updates direct sale only; an agency amount updates agency sale only.
- A notice without channel distinction updates both. `全部销售机构累计` is one shared ceiling and must
  not be added across channels.
- Restoring ordinary subscriptions is a subscription-status transition and does not cancel an existing
  monetary ceiling. An explicit restoration of large subscriptions sets `unlimited` only when it contains
  no replacement ceiling. Future automatic restoration is a separate transition.
- Merge notices by effective date and publication date. A same-day explicit ceiling constrains a general
  restoration regardless of announcement-index order. Conflicting same-day monetary ceilings remain
  unresolved unless a later dated transition establishes a new state.
- Bind share-table amounts and currencies to their disclosed trading codes. Cache all share events by
  document, then select the requested RMB share; never use another share's or currency's first amount.
- Unreadable or ambiguous active notices make the affected quota unknown. Never infer a value.
- Quota parser method 4 binds narrative multi-fund notices by numbered fund clauses, identity codes,
  effective dates, channel and investor type (`all`, `personal`, `institutional`). Continuations across
  PDF pages remain in their original clause. The introductory fund list identifies funds only; it
  never grants monetary rules to every listed code. Ambiguous ownership fails parsing, while a
  definitely different fund is audited as `not_applicable`. Preserve rule excerpts in the audit.
- Explicit personal rules override the personal part of general rules for the same dated transition;
  institution-only limits do not affect personal limits. Same-day conflicts and superseded failures
  are verified per fund, channel and investor. Validators require effective personal-applicable event
  evidence, reject unbound multi-fund rules, and compare published limits with candidate audit states.
  Method/fingerprint changes rebuild only quota results and re-fetch the source PDFs.
- A notice selected as quota-relevant by its title must produce at least one effective transition. If
  it does not, mark the quota unresolved instead of retaining an older announcement state.
- Archive notice IDs, titles, links, selected events and parse failures in the candidate audit. An older
  failed notice remains visible as superseded only after later effective, readable monetary transitions
  establish both channel states; a status-only restoration cannot clear that failure.

## Cache And Output

Each daily run revalidates ranking-critical sources rather than trusting the prior result. NAV history
uses `Last-Modified`; a `304` reuses normalized points only after the latest fund-page NAV date and value
agree. A changed source, missing validator, corrupt cache, or mismatch forces a complete download.

Each performance-qualified fund has one daily announcement-index snapshot shared by contract, holding,
and quota processing. A cold cache paginates until the legal-document history is seeded; later runs
check the first page and merge new IDs. Parsed contract profiles, report exposure, and quota transitions
are keyed by source announcement IDs, catalog fingerprints, and parser versions. A parser-version change
invalidates only its derived cache. Successful quota parses remain reusable across runs only with a
matching fingerprint of the quota parser, PDF extraction code and pypdf version. Legacy results without
that fingerprint are invalidated and their PDFs fetched again. Quota parse evidence is archived with
the candidate audit. A failed quota
parse is reused only within the current process and is retried with a fresh PDF after the next
announcement-index revalidation, so a transient PDF or extraction failure cannot permanently hide an
eligible fund.

PDF bytes remain cached by announcement ID. On a derived-result cache miss they must still be valid PDFs
with extractable text. Historical runs never consume a future NAV, benchmark point, allocation, or
announcement. Ranking-critical revalidation failure stops publication instead of falling back to the
previous day's ranking.

Every run writes an unpublished `run-metrics.json` with phase durations, categorized HTTP calls and
bytes, retries, conditional responses, PDF extractions, and cache statistics. GitHub Actions compares it
with the versioned pre-optimization baseline; performance misses warn but never bypass data validation.

The exchange-premium tab discovers the full delayed Eastmoney listed-fund set, then intersects it with
the fund metadata universe whose type starts with `QDII` or equals `指数型-海外股票`. This keeps all
listed QDII ETF and LOF shares, including non-US products, without a geography or benchmark allowlist.
The market list is fetched in stable 100-row pages. Quotes are fetched independently from the validated directory. Tencent is the primary quote source;
Eastmoney is tried only for failed products within the same 25-second deadline. Python daily generation
invokes the same Node adapter as CloudBase (Node.js is required). The adapter version and source are
preserved per record; old Eastmoney caches retain their source and timestamp. Tencent's own fund-page
mapping confirms field 78 is IOPV, 77 is premium, 81 is unit NAV without a date, 57 is turnover in
CNY 10,000, and 30 is source update time; evidence is recorded in `references/tencent-quote-contract.json`.
ETF records require IOPV; LOFs require a separately revalidated latest published NAV and date every round.
The undated Tencent NAV field never substitutes for the independent NAV fetch. A fallback replaces a
whole record, never just its price or reference. Requests use Tencent's query URL and a per-round cache
buster, plus no-cache headers. Tencent retries failed products once, including content failures or
older replica timestamps; successful products are not fetched again. This is the single retry, not an
additional retry layered over transport retries. Per-code NAV requests are shared within the round.
Older-than-retained timestamps after that retry also trigger the fallback; they never
overwrite a newer record. Future, duplicate, malformed or inconsistent quotes
are rejected. Tencent source time is not last trade time and its latency is not guaranteed; only
Eastmoney records carry the approximately 15-minute delay description.

The complete discovered catalog remains intact even when Tencent explicitly identifies a zero-price,
zero-turnover product as unlisted, delisted or suspended. These current-day source statuses appear in
`unavailable_products` with source URL and timestamp, and do not become valid price records. Tencent
field 40 status `N` is observed for a registered but not-yet-offered ETF and is treated like `U`
(unlisted) only when price and turnover are both zero. Unknown zero prices and missing records are
errors. No product-code whitelist is used. The live publication gate requires every catalog entry to
be covered by a fresh validated quote, a current evidenced exception, or a validated cached record
matched by product code. Fresh evidence must include Tencent SH ETF, SZ ETF and LOF samples;
a single successful quote cannot open the gate. Cached records use the same numeric, timestamp,
provenance, and premium-formula validators and carry `last_success_at`, `last_checked_at`, `stale_age`,
and the source failure streak. Coverage, cache metadata, and source diagnostics are committed in the
same transaction. The cache's catalog fingerprint is informational: a changed catalog retains valid
cached records for unchanged products, validates each record against its current catalog entry, ignores
removed products, and leaves added products without cache. Three completed CN exchange sessions produce a warning; more than seven
calendar days, an unknown source date, an unaccounted product, or no fresh evidence blocks publication.
Displayed premium is the negated source discount rate and must agree with `price / reference - 1`
within the price-tick tolerance. The daily run caches valid records individually; quote or reference
failure falls back per product with a visible timestamp and reportable warning but never weakens or
blocks ranking validation. The
browser refresh uses a CloudBase HTTP quote service and the same validation rules, keeping the entire
rendered value and its timestamp when a row fails. It does not directly query Eastmoney. Static
and refreshed records share one compact table sorted by premium descending. Dynamically discovered
products without either a valid current quote and reference or a validated cached quote are counted
but omitted from the output. The daily run revalidates the current announcement index only for
displayed QDII entries and selects the latest
product summary available by the ranking date, and parses the disclosed annualized comprehensive fund
operating expense. An unchanged summary may reuse its parsed cache. A new unreadable summary replaces
the old value with unavailable; only an announcement-index outage may reuse the last parsed value, which
is visibly marked stale. This expense is display-only, is already reflected in fund assets, and excludes
investor-specific brokerage commissions.

The independent service contract and `public/premium-snapshot.json` use schema 1. The snapshot includes
the complete discovered catalog, including entries with no usable quote. Its fingerprint covers sorted
code, market, name and type tuples. The HTTP function is packaged with the validated snapshot before
the page is published. A changed catalog requires reloading the page. Browser refresh does not add
products absent from the current rendered page or change its holding costs.

The service batches at most 50 codes per request, runs up to three requests concurrently, retries each
request once with an eight-second timeout, and has a 25-second source budget. LOFs require a same-round
NAV reference fetch. Entire records are retained on failure, including their original observation
time. Monotonicity checks cover quote timestamps, quote dates and NAV reference dates. These quotes do
not use the ranking's seven-publication-day rule. A successful retrieval can still carry a prior market
date (for example during holidays), which remains visible.
Explicit unlisted/suspended status exceptions also require a successful source fetch in this round.
Their `observed_at` records that fetch, while `source_updated_at` preserves Tencent's status timestamp,
which may remain on the last trading day over a weekend. A missing/unknown status or future source
timestamp cannot explain a missing quote. Cached status exceptions never replace source revalidation.

An ADMINONLY CloudBase collection stores records keyed by code inside each catalog state and a
transactional 35-second refresh lease. Complete fresh refreshes are shared for 60 seconds; failures and partial
refreshes cool down for 30 seconds. Cold starts may initialize only from the validated packaged snapshot,
marked cached_stale until revalidated. No valid records means unavailable, not fabricated prices. Cache
reads, source failures and rejected codes carry request IDs and source timestamps.

The HTTP route is WEB_SCF with path transmission enabled. Use the environment's actual HTTPSERVICE
domain returned by `tcb domains ls`, recorded in `references/premium-service.json`; older CLIs may print
an incompatible legacy service URL. The gateway supplies CORS headers once, and the handler rejects
origins other than the ranking site. No browser database permissions or credentials are provided.
Only GET/OPTIONS and the catalog parameter are accepted. Deploy and verify the backend (including a
validated upstream response) before publishing the frontend; otherwise retain the existing page.
For the established HTTP function, use `tcb config update fn` followed by
`tcb fn code update --deployMode zip`, with explicit `installDependency: true` in `cloudbaserc.json`.
The CLI excludes locally verified `node_modules` from the upload and installs the locked dependencies
in CloudBase. This keeps the direct ZIP below its 1.5 MiB limit and avoids the COS upload path's
additional `scf:GetTempCosInfo` permission. CLI 3.7.3's `fn deploy --force` drops `deployMode` when
overwriting an existing function, so it is not used for daily updates. A missing function, deployment
failure, or live-check failure still blocks publication.
Production Actions runs check the authenticated AppID/owner, HTTP function identity and private-cache
permissions before fetching ranking sources. Sanitized identity/check evidence is archived for 90 days;
cache permissions are read via DescribeResourcePermission because CLI 3.7.3's retired permission get
command exits successfully without making a request. The same checks run after function deployment;
no authorization-engine migration is performed.
function code, environment variables and credentials are not printed. The supplementary CAM policy in
`cloudbase-ci-function-policy.json` grants only GetFunction, UpdateFunctionConfiguration and
UpdateFunctionCode on this one function. Attach it to the CI principal identified by the same run,
preserving existing CloudBase permissions. Read checks never imply write authorization: recovery must
complete the production Actions deployment, live gate, static verification and notification.

JSON schema 15 is the structured source of truth. `records` contains the US main list,
`global_supplement.records` contains the supplement, and `exclusion_summary` records reason counts and
codes. `exchange_premium.records` contains the auxiliary snapshot of all discovered listed QDII products. Each ranking record has a
`routing_reason`; filters expose `us_main_exclude_keywords` and an empty
`global_exclude_keywords`. CSV and Markdown combine both lists with explicit list and routing fields. `latest.html` and
`public/index.html` are generated from the same payload and must be byte-identical.

The standalone `nasdaq100_otc.records` section is a name-based display ranking. It discovers all
OTC RMB A shares whose names match `纳斯达克100`, `纳指100`, or `NASDAQ 100`, while excluding standalone
ETF shares. Only this display list additionally verifies names with no explicit A/RMB marker against
the latest RMB product summary published on or before the ranking date. Its product overview must
uniquely match the fund code and short name and explicitly state RMB currency and ordinary open-ended
operation. Foreign-currency, back-end and non-target share classes remain excluded. Missing documents,
ambiguous multi-share mappings, identity conflicts or parsing failures exclude the supplemental candidate
with a code-specific warning. Investment scope and contract benchmarks cannot establish share eligibility.
The same-run announcement snapshot and existing PDF cache are reused for contract and fee parsing;
there is no persistent eligibility cache. Supplemental records carry `share_class_evidence` with identity,
verification method, currency, share attribute, operation mode, announcement ID, publication date and URL.
HTML details and Markdown disclose “人民币主份额，经产品概要确认”; CSV includes the evidence fields.
Shared share identification and US-main/global candidate discovery are unchanged; public schema stays 15.
Contract benchmark identity is displayed but never gates inclusion. It does not apply the
main ranking's age, return, quota, or purchase-status thresholds, so suspended products and records with
missing common-window NAV or fee data remain visible. The common start is set by the latest inception date
among candidates that are at least one calendar year old. Younger candidates remain visible without common
metrics until they reach one year. The end advances to the latest NAV date shared by all otherwise comparable
candidates on every run. Both boundaries use actual NAV dates. The start allows at most seven calendar days of delay; the end allows at most seven completed publication workdays,
and never interpolate values. The order is common-window adjusted return descending, annualized comprehensive
operating expense ascending, common-window CNY Nasdaq-100 tracking error ascending, smaller common-window
maximum drawdown, scale descending, and fund code ascending; unavailable values sort after available values.
Common Nasdaq fitting requires at least 45 weekly observations, 330 elapsed days, and 85% weekly coverage.
The public ranking schema is version 15 when this section is present.

Filters expose `three_year_boundary_tolerance_days: 7`. Each ranking record and CSV row includes
`three_year_boundary_shortfall_days` (zero for a complete window). Markdown, HTML, and email disclose
actual dates and shortfall for tolerance records. Validation independently checks the dates,
inception condition, shortfall, and matching warnings; generic history failures still block publication.
The normalized NAV cache schema is unchanged because derived returns are recalculated every run.

## Multi-Asset Valuation Research Page

The independent `/valuation/` route never changes QDII eligibility, routing, ordering, warnings, or
JSON schema. Its schema v3 overview contains three source modes. Snowball supplies current PE, PB,
ten-year source percentiles, ROE, dividend yield, and source rating for NDX, SP500, and GDAXI. The page
does not manufacture a history from these snapshots. The external gold page supplies its USD spot,
1/3/5/10-year and full-history model percentiles, residual, three factor values, freshness dates, and
source ratings. No source charts, backtests, position advice, or trading rules are republished.

The route without an `asset` query parameter is an overview-only comparison table. A valid
`?asset=<id>` opens a detail-only view with a return link and a source-grouped native asset selector.
Navigation preserves unrelated cache-busting and deployment query parameters. An unknown asset ID is
removed and returns to the overview instead of silently opening the configured default asset.

Three calibrated research proxies use Nasdaq daily closes and the DQYDJ monthly S&P 500 TTM PE series. For a
target ETF `T`, each model forms `R_m = mean(T)_m / mean(SPY)_m`, calibrates
`K = C_anchor * R_anchor / target_PE_anchor`, and publishes `PE_proxy_m = C_m * R_m / K`. The catalog
anchors are RSP 20.82 for 2025-06, EQWL 24.16 for 2026-03, and EWU 17.57 for 2026-07. The EWU path is
explicitly experimental because EWU tracks MSCI UK rather than FTSE 100, while its anchor comes from an
ISF FTSE 100 snapshot. It has no claimed error interval. RSP retains the observed 5%-20% external
snapshot error disclosure.

Each proxy keeps the latest 120 consecutive ended common months. Its percentile is
`100 * (count below + 0.5 * count equal) / 120`; P30/P50/P70 use inclusive linear interpolation. Proxy
details never contain source or house low/high labels and never present the values as official index PE.

The fourth proxy covers the Nasdaq-100 Technology Sector Market-Cap Weighted Index (NDXTMC). It joins
the conditionally fetched official Nasdaq workbook with date-chunked `HistoryChartData` POST responses,
deduplicates equal dates, rejects conflicting values, and requires a normal trading-day transition at
the static/live boundary. Its uncalibrated monthly score is
`S&P500_PE_m * (mean(NDXTMC)_m / mean(SPY)_m)`. Only the score's 120-month midrank percentile, window,
sample count, and P30/P50/P70 reference positions are published. The score is not a PE multiple or a
Nasdaq official PE, cannot be compared directly with Snowball PE, and receives no source or house rating.

Normalized source caches are separate files under `output/qdii-ranking/cache/index-valuation/` and are
fingerprinted by schema, complete asset-catalog hash, source identity, and parser version. Cold runs
fetch Snowball, gold, DQYDJ, RSP, EQWL, EWU, SPY, and NDXTMC concurrently. Hot runs conditionally revalidate
Snowball, gold, and the NDXTMC workbook, fully reparse DQYDJ, and merge roughly three months of each Nasdaq
series. The first fully fresh run in a new calendar month performs all five ten-year Nasdaq scans; a failed scan does not
advance the marker.

A source failure can use only a cache that passes its current fingerprint and structural checks. With
no cache, dependent assets remain visible as `unavailable`; unaffected assets still publish. A cached
dependency marks its assets `cached_stale`. Validation blocks only an all-unavailable page or a broken
artifact contract. Run metrics retain per-source duration, status, bytes, request mode, cache fallback,
and the hot `<10s`/`<300KB` and cold `<15s` warning targets. `latest.html` and
`public/valuation/index.html` must remain byte-identical.


## Complete Discovery, Audit, And Freshness (version 1)

The complete metadata type/share scope drives candidate discovery; institution holder rows are a
left join, not a universe filter. Holder pagination must have the reported count, unique codes, and
finite valid numeric values; retry the full fetch once on failure. Empty institutional ratios stay
unknown. Evaluate eligibility first, then block before ranking if an otherwise qualified candidate
has no institution ratio. Explicit fundraising and foreign-currency pages are diagnosed as excluded;
unparseable purchase status, missing required source fields, and critical parses block publication.
Normal-template pages with an explicit suspended purchase state and an explicitly blank inception
field may fail the purchase gate before scale/inception parsing. Keep the state text, unknown values,
source URL and `purchase_suspended` exclusion in the audit; do not infer a fundraising status or invent
scale/inception. Open or unknown purchase states and missing inception labels retain blocking parsing.
A page with an explicit inception date that fails the age gate is excluded as `inception_too_recent`
before scale parsing, keeping the date and source URL in the audit; older funds with missing required
fields still block.
Complete suspended pages retain their details for the independent OTC Nasdaq display list.

`references/ranking-baseline.json` is the last validated continuity snapshot, not proof of deployment.
It is committed with public pages only after tests and both artifact validators pass. Every previous
ranked code needs an assessment across both unchanged and changed holder periods. It is not a whitelist
and does not replace current sources. The first snapshot was bootstrapped from the verified September 24
artifact; subsequent snapshots include every discovered candidate. Production deployment is confirmed
separately by HTTP/content checks. Failed runs never promote the baseline.

`candidate-audit.json` version 1 stores each code's stages, terminal status, reason codes, evidence values,
thresholds, source URLs and dates. A failed run preserves blocked and not-evaluated candidates with the
failure stage. Public exclusion summaries are derived from these events; the ranking JSON references
the audit's SHA256. Diagnostics and generated artifacts are archived for 90 days even on failures.

The additive `freshness_policy_version: 1` changes source-tail freshness only: count publication days
strictly after the observation through the last ended source-local day, capped by the requested as-of
 date. Seven is inclusive. CN NAV uses the SSE securities calendar by default, XNDX uses Nasdaq holidays,
and CNY parity uses the official CFETS CNY calendar. Makeup work Saturdays are not publication days.
The versioned calendar contains official sources and verified closure dates for 2026; unsupported years
block and must be populated from official calendars before use. Cross-year windows require both years.

Explicit NAV-publication suspensions may be added to `nav_suspensions` with code, start, end,
published_date, scope `nav_publication`, evidence_text, official source_url, and source_sha256. The
reviewed evidence must expressly concern NAV disclosure, not subscription or redemption availability.
Re-fetch each applicable source and verify its content digest during every run; changed/unavailable
notices block. Future notices never apply retrospectively. No implicit offshore-market holiday
inference or invented disclosure-lag allowance is applied.

The page discloses generation time, observation date, raw calendar lag and publication-workday lag.
Calendar-adjusted acceptance is labeled, and is distinct from cached source failure. Existing same-run
source revalidation remains mandatory. Historical index/FX carry-forward and all start-boundary limits
still use seven calendar days; historical sample requirements are unchanged. The legacy
`max_source_staleness_days` field retains its historical matching meaning, while tail evidence uses
`max_publication_lag_days`. The valuation research page keeps its independent freshness model.
