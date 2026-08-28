# SimpleRCS Wiki

SimpleRCS is a lightweight, stream-based version control library for a
single document. It borrows the reverse-delta storage model from classic
RCS, then rebuilds it around modern concerns: stream-centric I/O, O(1) HEAD
access, unified handling of text and binary content, and an optional hash
chain with GPG signing on top.

This wiki exists so someone new to the codebase can figure out what's going
on and how things actually run, without spelunking through 5,000 lines of
Python first. The source is still the ground truth — this is just the
readable map of it.

## Reading order

If you're starting from scratch, go top to bottom.

1. [System Overview](System-Overview-en) — what SimpleRCS does and why it's shaped this way
2. [Source Code Map](Source-Code-Map-en) — package layout, what each file is responsible for
3. [Storage Format](Storage-Format-en) — the `.srcs` file format, block structure, hash chain
4. [Diff Engines](Diff-Engines-en) — StreamSequenceMatcher vs. the Myers implementations, and which one actually runs
5. [CLI Tools](CLI-Tools-en) — the command-line helpers under `tools/`

## Design notes / experiments

- [[Wiki Backend Design]] (Korean only) — what it takes to use SimpleRCS as the version
  engine behind a wiki, with real storage-backend benchmarks
- [[Write Durability]] (Korean only) — what survives an interrupted commit, measured,
  with RCS/git/hg compared (its §8 recommendation was overturned by the page below)
- [[Plan Atomic Commit]] (Korean only) — installing a commit with a temp file and
  `os.replace`. Cheaper than RCS's full rewrite because HEAD is stored last, so the
  unchanged part is a shared prefix. Implemented

## Korean

- [홈](Home)
- [시스템 개요](System-Overview)
- [소스 코드 지도](Source-Code-Map)
- [저장 포맷](Storage-Format)
- [Diff 엔진](Diff-Engines)
- [CLI 도구](CLI-Tools)

## Links

- Repository: https://github.com/wkpark/SimpleRCS
- License: Apache License 2.0
- Requires Python 3.13+, uses `uv` for dependency management
