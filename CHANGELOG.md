# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-29

### Added

- `canonical_uuid(text)` — parses a UUID and returns canonical lowercase text via `std.Uuid`.
- Two tests for the UUID helper (four tests total).
## [0.1.0] - 2026-12-29

### Added

- `sum_even` over `std.iter.filter_map_fold`.
- `join_csv` over a `std.bytes.Bytes` builder.
- Two tests and a `main` that prints both results.
- README with a captured screenshot, banner, mark and pass results.
- MIT license (NovaTerra Ventures LLC) and version metadata.
