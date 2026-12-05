# Changelog

All notable changes to Columbus are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `HOW-IT-WORKS.md` architecture walkthrough and offline unit test CI workflow (`.github/workflows/ci.yml`).
- Community templates (`CONTRIBUTING.md`, root `SECURITY.md`, GitHub issue forms, and pull request template).
- Top-of-fold 3-command quickstart with `uv` one-liners and thin Python/Diffuser usage snippet.

## [1.0.0] - 2026-11-27

### Added
- Initial audited public release of Columbus, the official approval-gated cloud GPU adapter for [Diffuser](https://github.com/Gavinbombay/Diffuser).
- Zero-dependency Python stdlib RunPod driver (`columbus/drivers/runpod.py`) supporting GraphQL Pods with ephemeral per-job `ed25519` SSH execution and REST v2 Serverless endpoints.
- Fail-closed human approval queue (`columbus/approval.py`) binding single-use tickets to the canonical SHA-256 of the job specification.
- Atomic `flock`-serialized `0600` USD budget ledger, balance floor checks, and per-job `max_usd` caps.
- Owned-only teardown with provider-ID verification, lane quarantine on ambiguous cleanup, and automated orphan reaper (`columbus_ctl.py reap`).
- Bounded HTTP error body reads and 32 deterministic offline unit tests (`tests/test_columbus.py`).
- Repository design assets (`docs/assets/`, `docs/badges/`) and security/design docs (`DESIGN.md`, `AUDIT.md`, `docs/SECURITY.md`, `NOTICE`).
