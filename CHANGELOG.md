# Changelog

All notable changes to this repository are documented here.

## [0.1.2] - 2026-12-31

Documentation and local kernel maintenance release.

### Changed

- README version references are updated to `0.1.2`, and an outdated tagline
  was removed; the main slogan and product category remain consistent with the
  current brand copy.
- Package version is now `0.1.2`.

### Added

- The local memory kernel adds paginated read helpers `list_records_page` and
  `list_forgotten_page` on `MemoryCore` for local tooling. They are Python API
  methods only; the MCP server still exposes the same 11 local tools, and the
  schema remains `2.2-s2`.

## [0.1.1] - 2026-12-30

Audit remediation for the initial public snapshot.

### Changed

- Removed the unused FTS5 index tables and their write paths; the SQLite schema
  is now `2.2-s2` and older `2.0-s2`/`2.1-s2` databases migrate without losing
  memory, evidence, or revision data. Standard-library SQLite no longer needs
  FTS5 or a specific SQLite version for trigram tokenization.
- Evidence recall scans up to 5,000 retained rows with a 2,000-character scoring
  prefix per row and a 2,000,000-character total scan budget.
- Memory scoring reads only a bounded prefix (8,000 characters total of
  statement, body, and tags).
- Retrieval keeps lexical matching and the accepted quality-baseline salience
  calibration; duplicate function characters in the multilingual filter were
  cleaned up. Query text is truncated to 200 characters, query-side features are
  precomputed, candidate text features use a bounded process-local cache
  (2,048 entries / 200,000 characters, never persisted, scores unchanged), and
  injection falls back to evidence only when no memory matches.
- README rewritten with install, verification, host configuration, security
  model, tool parameters, instructions, known limitations, and measured
  retrieval-latency guidance.

### Added

- MCP entrypoint options `--version`, `--check`, and `--help`; `python -m etch`
  starts the MCP server or checks the local database.
- Public regression tests (including a multilingual and mixed-script recall
  matrix), GitHub Actions CI, `SECURITY.md`, `CONTRIBUTING.md`, an issue
  template, `CHANGELOG.md`, `py.typed`, `MANIFEST.in`, and `.gitattributes`
  pinning all public text files to LF across checkouts.
- `schemaVersion` is included in `memory_status` output; JSON-RPC requests with
  `id: null` are rejected with `-32600`.

### Fixed

- Hardened transactions, input validation, Unicode handling, JSON parsing,
  idempotency scoping, state-scope checks, restore/tombstone semantics,
  concurrent update protection, secret filtering across all input channels,
  context sanitization, response trimming, and local file permissions.
- User-facing tool descriptions clarify `pause_memory`, `resume_session`,
  `supersedes`, and caller-supplied `source` metadata.
- Exported text files always use LF line endings independent of how the source
  files are checked out, and the export fails closed if any exported file
  contains CR or if the Apache-2.0 `LICENSE` text does not match the expected
  11,358-byte LF content.

## [0.1.0] - 2026-12-29

- Initial public snapshot: local memory kernel and standard MCP stdio server
  with 11 local tools.
