# Security Policy

## Supported Versions

| Version | Supported |
| --- | --- |
| `1.0.x` | Yes |

## Reporting a Vulnerability

Please report suspected security vulnerabilities privately through GitHub Security Advisories on this repository (`https://github.com/Gavinbombay/Columbus/security/advisories/new`) or privately to the maintainer before opening a public issue.

Include:
- Affected module or driver (`columbus/approval.py`, `columbus/drivers/runpod.py`, `columbus_ctl.py`, `columbus_worker.py`)
- Sanitized reproduction steps or unit test case
- Expected vs observed spend, credential, or teardown boundary behavior

Do not include live provider API keys, SSH private keys, or account IDs in vulnerability reports, issues, or pull requests.

## Detailed Threat Model & Controls

For full details on approval binding, `0600` credential isolation, ephemeral SSH keys, and owned-only cleanup guarantees, see [docs/SECURITY.md](docs/SECURITY.md), [DESIGN.md](DESIGN.md), and [AUDIT.md](AUDIT.md).
