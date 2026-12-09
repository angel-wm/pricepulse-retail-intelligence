# Current state

**Status: Complete and published.** Phase 5 closed on 2026-11-25. Phase 3 closed in Jira on 2026-12-05. All six phases are closed.

PULSE-12 implements bounded SPAR 8702 and Kaufland 5630 Scrapy acquisition, source-specific parsing and synthetic tests. One file per retailer for 2026-11-17 was retrieved and parsed in bounded local smoke tests. See [Validation](VALIDATION.md) and [Acquisition](ACQUISITION.md). These checks do not establish production reliability.

PULSE-13 adds bounded retry and timeout policies, classified failure logging, incomplete-response rejection and request-policy tests. A bounded SPAR smoke test recorded request counts and statuses; see [Validation](VALIDATION.md). PULSE-14 contract and schema cases have passed local synthetic tests.

PULSE-44 added checks-only GitHub Actions; PULSE-19 expanded CI and operational recovery. The reviewed code baseline passed 62 local tests and hosted CI; see [Validation](VALIDATION.md).

Phase 2 delivered the PostgreSQL schema, local-file ingestion and explicit comparison review. A private review loaded and replayed one historical file per source and reconciled row counts. Four sample pairs were approved from the 6,418 eligible pairs for 17 November, and the SQL view reconciled the verified prices. See [PostgreSQL](POSTGRESQL.md) and [Validation](VALIDATION.md).

Phase 3 has a local run journal, three-store batch, feed completeness and index discovery checks, provisional quality signals, explicit PostgreSQL ingestion recovery and a local collection-only task. The normal 12:20 Bogotá tick started automatically on 25 November 2026. It captured Kaufland and Konzum and left an incomplete marker after SPAR changed its CSV layout. The updated parser accepted both layouts, and a separate SPAR retry recovered its 32,329 listed prices. On 26 and 27 November, SPAR and Kaufland succeeded, while Konzum discovery found no file for the selected store and date in either run. Both batches remained incomplete. The planned 06:20 Bogotá test was waived by the owner. The official Konzum index moved downloads to a CDN. The collector recognizes the published CDN links and applies the scoped unavailable-file policy when only CDN robots.txt returns HTTP 403. The bounded 27 November manual batch then succeeded for all three stores, including 26,641 usable Konzum prices. See [the CDN resolution](VALIDATION.md#konzum-cdn-capture-recovery--2026-11-27). A controlled Windows task stop validated marker preservation and restart with synthetic input. Across the four daily markers from 24 to 27 November, one three-store batch completed. See [Phase 3 operational review](VALIDATION.md#phase-3-operational-review--2026-11-27). See [Reliability](RELIABILITY.md) and [Validation](VALIDATION.md#regular-windows-tick-and-spar-schema-recovery--2026-11-25).

Phase 4 delivered an interactive English Tableau snapshot built from real data for two stores and two dates. It covers 112,170 listed-price observations, 17,803 same-store comparisons, four approved cross-store gaps and source-file quality. The three-store workbook supersedes that Tableau package. Additional pair review and automatic refresh remain open. See [Tableau analytics](TABLEAU.md) and [Validation](VALIDATION.md).

Phase 5 closed after end-to-end validation, a reproducible Windows and PostgreSQL setup, and delivery of the public Tableau portfolio. The technical review covered the original two-store baseline. The published workbook covers three stores and has its own Desktop verification. See [Phase 5 closeout evidence](VALIDATION.md#phase-5-closeout--2026-11-25).

[PULSE-46](https://angel231995.atlassian.net/browse/PULSE-46) adds Konzum 1280 as the third local source. The manual and scheduled collectors use the three-store cohort. Apply the schema update before loading into an existing database. The [portfolio workbook and screenshots](TABLEAU.md#portfolio-workbook) cover all three stores on 17 and 23 November 2026. The workbook includes 165,322 listed prices, 41,363 same-store comparisons and 13,700 searchable shared barcodes for 23 November. Four of the barcode matches passed manual review. Lidl remains outside the release scope.

On 24 November, the installed Windows task captured all three source files and
finished with code 0 and no quality alerts. [Validation](VALIDATION.md#installed-windows-collection-with-three-retailers--2026-11-24)
records the evidence and the limit on determining the original trigger.

## Phase 3 closeout

On 2026-12-08, the owner confirmed that the scheduled collection ran automatically after the PC was turned on, once the configured due time had passed. This confirms automatic execution on a later eligible tick. The confirmation establishes one observed case. See [closeout evidence](VALIDATION.md#phase-3-closeout-and-owner-confirmation) for the evidence limits.

The [Phase 3 epic](https://angel231995.atlassian.net/browse/PULSE-4) and [PULSE-18](https://angel231995.atlassian.net/browse/PULSE-18), [PULSE-19](https://angel231995.atlassian.net/browse/PULSE-19) and [PULSE-20](https://angel231995.atlassian.net/browse/PULSE-20) are Done. A measured multi-day baseline remains a limitation of the published evidence.
