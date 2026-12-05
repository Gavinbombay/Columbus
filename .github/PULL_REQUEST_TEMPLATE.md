## Summary

<!-- Briefly describe what this PR changes and why. -->

## Checklist

- [ ] PR title follows Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`).
- [ ] All offline unit tests pass (`python3 -B -m unittest discover -s tests -v`).
- [ ] Linter check (`uvx ruff check columbus columbus_ctl.py columbus_worker.py tests`) reviewed for modified Python files.
- [ ] Hygiene check (`crew-scan.py`) passes with `0` hits; no API keys, tokens, or private LAN IPs introduced.
- [ ] Zero external runtime dependencies preserved (Python stdlib only).
- [ ] Approval gate, budget ledger, and owned-only teardown invariants remain intact.
