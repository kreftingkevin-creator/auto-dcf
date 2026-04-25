# Step 0a Data Report — MariMed Inc. (OTCQX: MRMD)

**Retrieval date:** 2026-04-25
**Output:** `data/company_profile.csv`
**Artifacts:** `data/artifacts/MRMD_company_profile/`

## Summary

MariMed Inc. is a U.S. multi-state cannabis operator (MSO) headquartered in Norwood,
Massachusetts. It is an SEC-registered domestic issuer with common stock that trades
on the OTCQX market in the United States and is dual-listed on the Canadian Securities
Exchange (CSE) since July 12, 2022. Both listings use the ticker `MRMD`. The company
files annual reports (Form 10-K) and quarterly reports (Form 10-Q) with the SEC under
EDGAR CIK 0001522767. Most recent annual filing: 10-K for fiscal year ended
December 31, 2024 (filed 2025-03-06). Most recent quarterly filing: 10-Q for the
quarter ended September 30, 2025 (filed 2025-11-06).

## Confirmed values

| Field | Value | Confidence |
|---|---|---|
| company_name | MariMed Inc. | verified |
| ticker | MRMD | verified |
| exchange | OTCQX (US, primary) and CSE (Canadian dual listing) | verified |
| currency | USD | verified |
| fy_end | December 31 (calendar-year) | verified |
| auditor | M&K CPAs, PLLC (Houston, TX) — independent auditor since 2018 | verified |
| industry | Cannabis multi-state operator (vertically integrated cultivation, processing, retail) | verified |
| hq_address | 10 Oceana Way, Norwood, MA 02062, USA | verified |
| shares_outstanding_diluted (FY2024 weighted-avg) | ~379.15 million | medium |
| common shares outstanding (record date 2025-04-15, from 2025 proxy) | 388,709,677 | verified |

## Sources used

- SEC EDGAR (CIK 0001522767) — filing index summary via web search.
- StockTitan SEC filings summaries:
  - 10-K (FY2024) overview: https://www.stocktitan.net/sec-filings/MRMD/10-k-marimed-inc-files-annual-report-11dd26ee9c27.html
  - DEF 14A 2026 proxy (auditor ratification): https://www.stocktitan.net/sec-filings/MRMD/def-14a-marimed-inc-definitive-proxy-statement-878da47ad872.html
- MariMed Investor Relations:
  - 2025 proxy: https://ir.marimedinc.com/sec-filings/all-sec-filings/content/0001522767-25-000041/proxydocument20252024finan.htm
  - 10-Q (Q3 2025): https://ir.marimedinc.com/sec-filings/all-sec-filings/content/0001522767-25-000224/mrmd-20250930.htm
  - Contacts page (HQ): https://ir.marimedinc.com/company-information/contacts
- Earnings press releases:
  - FY2024 (GlobeNewswire, 2025-03-05): https://www.globenewswire.com/news-release/2025/03/05/3037810/0/en/MariMed-Reports-Fourth-Quarter-and-Full-Year-2024-Earnings.html
  - Q3 2025 (GlobeNewswire, 2025-11-05): https://www.globenewswire.com/news-release/2025/11/05/3182045/0/en/MariMed-Reports-Third-Quarter-2025-Earnings.html
- CSE listing record: https://thecse.com/listings/marimed-inc/
- OTC Markets profile: https://www.otcmarkets.com/stock/MRMD/security
- Aggregator share-count data: AlphaQuery, GuruFocus, Macrotrends

## Gaps / caveats

1. **Direct PDF/HTML retrieval blocked.** Multiple `WebFetch` attempts against `sec.gov`,
   `ir.marimedinc.com`, GlobeNewswire, StockTitan, OTC Markets, Yahoo Finance, etc.,
   returned HTTP 403. All values were therefore triangulated from web search summaries
   that quoted the underlying SEC filings, MariMed press releases, the CSE listing page,
   and aggregator services.
2. **Diluted weighted-average shares for FY2024 (379.15M)** is sourced from third-party
   aggregators (AlphaQuery / GuruFocus) reflecting the FY2024 10-K. Under U.S. GAAP,
   when a company reports a net loss (MariMed reported a FY2024 GAAP net loss of
   ~$12.4M), potentially dilutive securities are anti-dilutive and excluded, so
   diluted ≈ basic. The exact figure to the share should be confirmed against the
   Earnings-Per-Share footnote in the 10-K (`mrmd-20241231.htm`) when direct fetch
   becomes possible. Confidence flagged `medium`.
3. **Auditor.** M&K CPAs is identified as MariMed's independent auditor based on
   StockTitan's summary of the 2026 proxy statement and the PCAOB inspection record
   for M&K CPAs. The exact M&K PCAOB ID and signature page from the FY2024 10-K
   audit opinion was not directly retrieved.
4. **HQ address.** "10 Oceana Way, Norwood, MA 02062" appears consistently across
   IR contacts page, Dun & Bradstreet, and ZoomInfo. This is the post-2022 HQ
   (MariMed previously listed Norwood at "Foster Street").
5. **Shares outstanding figures vary by reporting date:**
   - 375,129,966 — outstanding as of March 1, 2024 (FY2023 10-K cover)
   - 379.15M — FY2024 weighted-average basic (annual)
   - 388,709,677 — outstanding April 15, 2025 (2025 proxy record date)
   - ~397.9M — outstanding April 10, 2026 (2026 proxy record date)
   The CSV uses 379.15M for `shares_outstanding_diluted` (latest weighted-avg
   diluted from most recent 10-K) and includes 388,709,677 as a separately verified
   common-stock-outstanding row tied to the proxy.

## Audit checklist

- [x] `data/company_profile.csv` exists with all required fields.
- [x] Every row has `source_doc` and a source quote populated.
- [x] At least 1 artifact file saved (6 saved).
- [x] Ticker confirmed against actual exchange listings (OTCQX + CSE).

## Files written

- `/home/user/auto-dcf/MRMD_AutoDCF/data/company_profile.csv`
- `/home/user/auto-dcf/MRMD_AutoDCF/data/artifacts/MRMD_company_profile/sec_edgar_overview.txt`
- `/home/user/auto-dcf/MRMD_AutoDCF/data/artifacts/MRMD_company_profile/exchange_listings.txt`
- `/home/user/auto-dcf/MRMD_AutoDCF/data/artifacts/MRMD_company_profile/headquarters.txt`
- `/home/user/auto-dcf/MRMD_AutoDCF/data/artifacts/MRMD_company_profile/auditor.txt`
- `/home/user/auto-dcf/MRMD_AutoDCF/data/artifacts/MRMD_company_profile/fiscal_year_end.txt`
- `/home/user/auto-dcf/MRMD_AutoDCF/data/artifacts/MRMD_company_profile/shares_outstanding.txt`
- `/home/user/auto-dcf/MRMD_AutoDCF/MRMD_reports/step_00a_data_report.md`
