# Contributing to Columbus

Thank you for contributing to Columbus. Keep changes minimal, stdlib-only, and strictly fail-closed on spend and resource custody.

## Branching & Commit Style

- Create a short-lived branch off `main` (for example, `feat/driver-retry`, `fix/reaper-edge`, or `docs/quickstart`).
- Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages and PR titles:
  - `feat(<scope>): ...`
  - `fix(<scope>): ...`
  - `docs(<scope>): ...`
  - `test(<scope>): ...`
  - `refactor(<scope>): ...`
  - `chore(<scope>): ...`

## Local Verification

Before opening a pull request, run the offline verification suite matching `.github/workflows/ci.yml`:

```sh
# 1. Run all 32 offline deterministic unit tests (zero network calls)
python3 -B -m unittest discover -s tests -v

# 2. Optional lint check with ruff (via uvx)
uvx ruff check columbus columbus_ctl.py columbus_worker.py tests
```

## Hygiene & Security

- Run the repository hygiene scanner (`crew-scan.py`) when available and verify `0` hits before pushing.
- Never commit API keys, bearer tokens, private LAN IPs, or live RunPod account identifiers.
- Preserve fail-closed approval checks, `O_NOFOLLOW` + `0600` credential loading, bounded HTTP/SSH reads, and owned-ID-only teardown.
- Keep zero external runtime dependencies (Python 3 standard library only).
- Avoid em dashes and en dashes in docs, comments, and commit messages.
