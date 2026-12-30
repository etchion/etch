# Contributing

Thank you for your interest in Etch.

## Issues and pull requests

- Open an issue using the templates for a reproducible bug, a feature request,
  or a documentation or host configuration question.
- Keep pull requests small and focused. Describe the behavior change and the
  tests that cover it.
- Report security problems privately as described in [SECURITY.md](SECURITY.md),
  not in a public issue.
- Do not include real credentials, personal data, private conversation text, or
  production database files in issues, pull requests, fixtures, or logs.

## Development setup

Python 3.10 or newer is required. From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
```

On Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
```

Run the checks:

```bash
python -m pytest -q
ruff check src tests
```

The package is pure Python and uses only the standard library at runtime. The
local kernel must not introduce network calls, telemetry, or external model
calls. Tests must use temporary directories and `ETCH_HOME`; never read or write
the real user data directory.

## Code style

- Follow the existing style and keep the Ruff configuration passing.
- Keep lines at or under 100 characters where practical.
- Add or update regression tests for behavior changes, especially around
  persistence, revisions, retrieval bounds, and MCP protocol handling.
- Preserve the public tool contract unless a change is explicitly documented.

## License

By contributing, you agree that your contributions are licensed under the
Apache License 2.0 (see [LICENSE](LICENSE)).
