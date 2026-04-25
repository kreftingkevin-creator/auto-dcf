# AutoDCF Build State: MRMD

## Current Step: 0 (Phase 1 — Data Acquisition)
## Status: in_progress
## Audit Iteration: 1

## Environment Notes
- This project is being bootstrapped inside the `auto-dcf` skill repo on branch
  `claude/add-mrmd-usd-conversion-YM54J` (skill repo conventions normally place
  output in a sibling directory; we're committing here so the work ships with
  the branch).
- The four specialized subagents (`autodcf-data-researcher`, `autodcf-builder`,
  `dcf-auditor`, `autodcf-adversarial`) are NOT available in this environment.
  Phase 1 is being run via `general-purpose` agents with web tools instead.
  Audit fidelity is therefore lower than a normal AutoDCF build — the validation
  gate (0g) is still applied but no adversarial audit pass is run.
- Phase 2 (model build) and Phase 3 (integration audit) are NOT executed in
  this branch.

## Company
- Ticker: MRMD
- Exchange: OTCQX (also Canadian Securities Exchange as MRMD)
- Reporting currency: USD (no FX conversion needed)
- Industry: Multi-state cannabis operator (MSO)

## Phase 1 Status

| Sub-step | Output | Status | Notes |
|----------|--------|--------|-------|
| 0a | data/company_profile.csv | pending | |
| 0b | data/financials.csv | pending | 4yr IS/BS/CF |
| 0c | data/financials.csv (append) | pending | PP&E breakdown, tax, debt notes |
| 0d | data/peers.csv | pending | 5+ cannabis MSO peers |
| 0e | data/market_data.csv | pending | Rf, ERP, CRP |
| 0f | data/assumptions.csv | pending | 8 driver groups Best/Base/Worst |
| 0g | step_00g_validation_report.md | pending | BLOCKING gate |

## Report Index
| Sub-step | Report |
|----------|--------|
| 0a | MRMD_reports/step_00a_data_report.md |
| 0b | MRMD_reports/step_00b_data_report.md |
| 0c | MRMD_reports/step_00c_data_report.md |
| 0d | MRMD_reports/step_00d_data_report.md |
| 0e | MRMD_reports/step_00e_data_report.md |
| 0f | MRMD_reports/step_00f_data_report.md |
| 0g | MRMD_reports/step_00g_validation_report.md |
