# Changelog

## 1.0.1 (2026-12-26)
- Sensitivity output now reports `top_decile_retained` and `top_decile_jaccard`. v1.0.0 labelled the Jaccard value
  "overlap" and its docs/release notes described it as the share of counties kept, which overstated the effect of
  dropping HPSA (55% of top-decile counties remain, not 38%).
- `check-release` and `download` now look up the newest PLACES release in the data.cdc.gov catalog. CDC publishes each
  release as a new dataset id, so v1.0.0's check (fixed ids) could not have detected a new release.

## 1.0.0 (2026-10-11)
First release. Burden is **PLACES-based only**: CDC WONDER mortality is supported by the pipeline but not included in
this release (WONDER has no bulk county API; the export is manual).
- Data: PLACES 2025 release, SVI 2022, RUCA 2020, HRSA primary-care HPSA (downloaded 2026-10-09).
- 2,957 counties and 78,815 tracts scored; Kentucky and Pennsylvania have no PLACES 2025 core estimates and are not
  scored (see `docs/methods.md`).
- Static interactive map (`site/`), county and per-state tract layers, Connecticut planning regions.
- Fixed `gapatlas sensitivity` on installs without scipy.
- `gapatlas sensitivity` (weight and leave-one-out variants, rank correlation and top-decile overlap).
- Source loaders, gap index, build and PLACES release check, with unit tests on synthetic data.
