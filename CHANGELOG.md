# Changelog

## 2026.11.29 — 2026-11-29

- Initial public release.
- 2488 brokers, 2172 licence records, 88 regulator/region groups.
- Licence references split out of free text into `licence_kind` / `licence_ref` /
  `licence_note` / `licence_raw`; 2053 records carry a resolvable reference.
- Regulator codes normalised across short codes and full names; shared codes carry a
  region suffix (`FMA`, `FMA-AT`, `FMA-LI`).
