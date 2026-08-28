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

## [2026-08-27] ingest | Write durability and crash recovery

- Source: `simple_rcs/simple_rcs.py` `commit()` write path; RLIMIT_FSIZE
  interruption sweep run against a real commit; GNU RCS 5.10.1 source
  (`src/rcsedit.c`, `src/b-fro.c`, `src/base.h`) and its `ci`/`co` binaries;
  git source (`lockfile.h`, `write-or-die.h`, `pack-write.c`, `object-file.c`);
  Mercurial 7.2.4 source (`transaction.py`, `revlog.py`,
  `revlogutils/deltas.py`) plus a 401-commit repo built by running hg from that
  source tree
- Tier: Current analysis (failure map and cross-system comparison are measured
  and reproducible) + plan/proposal (options A/B/C and the recommendation are
  not implemented)
- Created: [[Write Durability]]
- Updated: [[Home]] design-notes section
- Notes: Every cross-system claim was read out of source or reproduced, not
  recalled. Two things that contradicted the initial framing and were corrected
  in place: RCS is a *hybrid* (trunk reverse-delta, branch forward-delta —
  verified by inspecting a branched `,v`), and RCS's full rewrite is worse than
  our tail rewrite on the bit-flip axis even though it is better on the crash
  axis, because every commit passes the whole history through RAM and `rename()`
  then makes the corruption atomic and undetectable. The `verify()` KeyError
  found during this work is fixed separately in PR #17; the rest is unimplemented.

## [2026-08-28] ingest | Atomic commit, and refreshing the core pages against source

- Source: `simple_rcs/simple_rcs.py` (`_rewrite_head`, `_atomic_rewrite_head`,
  `_copy_prefix`, constructor), `simple_rcs/codec.py` (`encode_binary`),
  `simple_rcs/gitpatch.py`, each `tools/*.py` argparse block, CPython's
  `shutil` (`_USE_CP_SENDFILE`), plus timing and crash-injection runs against
  real stores. SimpleRCS PRs #19–#25.
- Tier: Current system (implemented and merged; released as 0.2.6)
- Created: [[Plan Atomic Commit]]
- Updated: [[Storage Format]], [[Source Code Map]], [[System Overview]],
  [[CLI Tools]] and their `-en` counterparts; [[Write Durability]] §8;
  [[Home]]
- Notes: The core pages had not been touched since the 2026-08-04 ingest and
  had drifted in ways that mattered. [[Storage Format]] still described the
  commit as an in-place `seek`/`write`/`truncate` over the live HEAD — that is
  now only the memory/caller-stream path — and still documented the binary
  field as `;base64,` when the tag is one of `raw`/`base64`/`base85`, escaping
  is unconditional, and the length counts post-escape bytes. The `@` parity
  rule that makes block framing decidable was not written down anywhere.
  [[Source Code Map]] was missing `gitpatch.py` and `matchers.py`, `get_bytes()`,
  and had stale counts (1,848 lines / 61 tests, now 2,344 / 186).
  [[CLI Tools]] was missing `srcs_commit --encoding` and `srcs_diff --binary`.
- Correction found while verifying: the [[CLI Tools]] `srcs_diff` examples were
  wrong from the first ingest — they passed `my_doc.txt.srcs`, but the tool
  resolves the *tracked* file name and would look for `my_doc.txt.srcs.srcs`.
  Every command on the page was re-run before being written down; the
  `--binary` example is a verified `git apply` / `git apply -R` round-trip.
  The inconsistency it exposed (three tools take the `.srcs` path, two take the
  tracked file, one takes either) is recorded rather than papered over.

## [2026-08-28] review | Full wiki review against source, diff-engine claims corrected

- Source: `simple_rcs/matchers.py` (`DEFAULT_ORDER`, `ACTIVE_BACKEND`,
  `SIMPLE_RCS_MATCHER`), a live `uv run tools/bench_diff.py --size 200
  --diff-ratio 0.1 --runs 3`, `tools/srcs_diff.py` argparse,
  `docs/parser_benchmark.md`, `simple_rcs/adapters.py`
- Tier: Current system
- Updated: [[Diff Engines]], [[Source Code Map]] and their `-en`
  counterparts; [[Storage Format]] (+`-en`) diagram; [[Wiki Backend Design]];
  [Home (English)](Home-en)
- Notes: The largest finding was that [[Diff Engines]] had the backend story
  exactly backwards. It said `StreamSequenceMatcher` was the only engine on the
  commit path and the Cython Myers matchers were benchmark-only. `matchers.py`
  resolves `dmp_cython` -> `ses_cython` -> `stream`, and `ACTIVE_BACKEND` is
  `dmp_cython` wherever the extensions built — the Cython matcher is the
  default and `StreamSequenceMatcher` is the fallback. The same wrong claim was
  duplicated in [[Source Code Map]], found by grepping the corrected phrases
  across every page rather than trusting the first fix.
- The page also carried three unrelated measurements as one: an unsourced
  "Cython is 15-26x faster", the parser page's 10-28x (regex vs no_regex), and
  its 5-10x (an *estimate* for a parser port that was never done). Replaced
  with a fresh benchmark run: Cython DMP 3.3 ms, StreamSequenceMatcher 47.4 ms,
  pure-Python DMP 983.6 ms, all producing identical opcodes.
- [[Wiki Backend Design]] §3 described the in-place tail rewrite as how commits
  work, which the storage-backend comparison in §4 rests on. Annotated rather
  than rewritten: that is now only the memory/caller-stream path, so the
  "filesystem is native" reasoning now fits the Large Object adapter better
  than the filesystem. The §5 measurements are unaffected because the benchmark
  scripts use `SimpleRCS(None)`.
- Added a `flowchart` of the commit write path to [[Storage Format]] (+`-en`):
  the two backends now diverge, and which one overwrites live data is the point
  a reader most needs to see at a glance.
- Link check: every `[[wiki link]]` and inter-page Markdown link resolves to an
  existing flat page. No nested paths, no orphans, no secrets found.
