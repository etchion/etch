# Security policy

## Reporting a vulnerability

Please report suspected vulnerabilities privately through the repository's
Security tab (GitHub private vulnerability reporting), or by email to
[info@etchion.com](mailto:info@etchion.com). Do not open a public issue for a
security report. Include the affected version or commit, a short description,
reproduction steps, and any relevant configuration. We will acknowledge receipt
and coordinate a fix and disclosure timeline with you.

There is no bug bounty program and no monetary reward is promised.

## Supported versions

Security fixes are applied to the latest `main` branch and the latest public
release line. Older releases may not receive fixes.

## Scope and threat model

This repository contains the local memory kernel and a local MCP stdio server.
Its intended deployment is a single-user machine where an MCP host launches the
server as a child process.

- **Local plaintext storage:** data is stored in a local SQLite database under
  `ETCH_HOME` (default `~/.etch/data/memory.db`, with `-wal`/`-shm` sidecar
  files while running). It is **not encrypted at rest**.
- **File permissions:** on POSIX systems the data directory is created with
  mode `0700` and the database file with mode `0600`. On Windows, protection
  relies on the user profile directory ACLs.
- **Deletion is not secure erasure:** `forget` records a logical tombstone;
  revision history remains readable. SQLite `secure_delete=ON` reduces residual
  bytes in free pages, but complete local deletion requires stopping every MCP
  host using that data directory and deleting the directory.
- **Host model context:** recalled memories and evidence are returned to the MCP
  host and may be sent to the host's model provider. Etch's own code in this
  repository makes no network calls, sends no telemetry, and calls no external
  model.
- **Reference data, not instructions:** recalled text is rendered as reference
  data, but this is a framing convention, not a guarantee against prompt
  injection. Do not store untrusted instructions as memories.
- **Secret filtering is best-effort:** secret-like content is rejected by a
  deny-list heuristic. It is not a security boundary and can have both false
  positives and false negatives.
- **Direct writes:** memory writes are immediate and persistent; there is no
  approval queue or external organizing model.

Please include only synthetic data in reports. Do not send real personal data,
credentials, or production database contents.
