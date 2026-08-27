# Wiki Log

Append-only ingest history for this wiki.

## [2026-08-04] ingest | Initial system map from source

- Source: `simple_rcs/*.py`, `tools/*.py`, `README.md`, `pyproject.toml`,
  `tests/unit_tests/` (direct source reading, no external notes)
- Tier: Current system
- Created: [[Home]], [[System Overview]], [[Source Code Map]],
  [[Storage Format]], [[Diff Engines]], [[CLI Tools]], and their `-en`
  counterparts (12 pages total)
- Updated: n/a (first pass)
- Notes: Verified against current source, not just README prose —
  `_format_block`/`calculate_block_hash` read directly for
  [[Storage Format]], public method list read directly for
  [[Source Code Map]], CLI argument lists read directly from each
  `tools/*.py` for [[CLI Tools]]. `README.md`'s comparison table and
  feature list were used as a cross-check, not copied verbatim.

## [2026-08-04] ingest | Wiki-Backend-Design page relocated from main repo

- Source: `docs/wiki_backend_design.md` in the main `SimpleRCS` repository
  (design notes + real SQLite benchmarks from an earlier session on using
  SimpleRCS as a wiki-page version-control backend)
- Tier: Current analysis / design notes (storage-backend benchmarks are
  verified/reproducible; the "recommended direction" section is a
  proposal, not implemented)
- Created: [[Wiki Backend Design]] (Korean only — no English counterpart
  yet)
- Updated: [[Home]], [Home (English)](Home-en) link sections
- Notes: Moved, not duplicated — the file no longer exists under
  `docs/` in the main repo. Benchmark scripts referenced from this page
  live in the main repo's `scripts/`, not in this wiki.

## [2026-08-27] correction | Re-measured 5-1 after a commit() return-value fix

- Source: re-run of `scripts/wiki_sqlite_bench.py` in the main repo, after
  fixing `SimpleRCS.commit()` returning the whole stream instead of the
  version string on in-memory (BytesIO) instances
- Tier: Current analysis (measured, reproducible)
- Created: n/a
- Updated: [[Wiki Backend Design]] §5-1 table and commentary, §5-2 per-commit
  timings
- Notes: The old §5-1 numbers stored a full stream copy in the `version`
  column, which inflated design B. Design B is in fact flat as the theory
  predicts; the earlier "B gets slower than A" claim was a measurement
  artifact and is now retracted in place. The page's conclusion (a single
  BLOB column is good enough at wiki scale) is unchanged.
