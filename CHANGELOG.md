# Changelog

## 2026.12.02 — 2026-12-02

- Data snapshot refreshed from the paipaifx.com regulatory dataset.
- 2488 brokers, 2658 licence records, 114 regulator/region groups.
- Licence references split out of free text into `licence_kind` / `licence_ref` /
  `licence_note` / `licence_raw`; 2633 records carry a resolvable reference.
- Regulator codes normalised across short codes and full names; shared codes carry a
  region suffix (`FMA`, `FMA-AT`, `FMA-LI`).
