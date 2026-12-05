# How Columbus Works

## Overview

Columbus is a Python standard-library cloud GPU adapter for **Diffuser** (`columbus_worker.py` + `columbus_ctl.py`). It separates agent compute requests from cloud provisioning authority using a mandatory human approval gate, a `flock`-serialized USD budget ledger, ephemeral per-job `ed25519` SSH execution, and owned-only teardown with orphan reconciliation.

## Step-by-Step Job Flow

1. **Diffuser dispatch**: An agent submits an async job to Diffuser (`columbus.runpod.pod.exec/v1` or `columbus.runpod.serverless.exec/v1`). Diffuser invokes `columbus_worker.py` over stdin/stdout JSON using `--lane`, `--mode`, `--state-dir`, `--budget-cap-usd`, `--max-usd-per-job`, `--max-walltime`, `--idle-timeout`, and `--approval-ttl`.
2. **Read-only inspection and estimation**: Actions `status` and `estimate` query live provider balance, GPU pricing, owned pods, and remaining `BudgetLedger` headroom without allocating cloud resources.
3. **Human approval gate (`columbus/approval.py`)**: Action `stage` (or `exec` without a pre-approved ticket) writes a `0600` ticket under `<state_dir>/approvals/` bound to `canonical_spec_hash(spec)`. Nothing billable starts until the operator runs `columbus_ctl.py approve <ticket_id>`. Approval consumption is verified atomically under `flock`.
4. **Atomic budget reservation and custody intent (`columbus/controller.py`)**: Before calling the provider `create()` API, `ColumbusController` reserves `estimated_max_usd` in `budget_ledger.json` and writes `seat-0.intent.json` recording the worker PID and exact owned resource tag (`diffuser-columbus-<lane>-<nonce>-g<n>`).
5. **Provisioning and execution (`columbus/drivers/runpod.py`)**:
   - **Pods (`--mode pod`)**: Loads the RunPod API key per request (`O_NOFOLLOW` + `fstat` `0600` check), generates a single-use `ed25519` keypair in a `0700` temp directory, creates a RunPod Pod via GraphQL (`https://api.runpod.io/graphql`), waits for TCP/22 within `startup_timeout_secs` (default `420s`), runs the base64-encoded command over SSH under `idle_timeout_secs` (default `600s`) and `max_walltime_secs` (default `3600s`), and cleans up the keypair in `finally`.
   - **Serverless (`--mode serverless`)**: Submits and polls jobs against RunPod REST v2 (`https://api.runpod.ai/v2`).
6. **Bounded artifacts (`columbus/artifacts.py`)**: Output files are validated against `SAFE_NAME_RE`, written atomically with `0600` permissions, and returned with SHA-256 receipts (hard caps: `4` files, `64 MiB` per file, `128 MiB` total).
7. **Owned-only teardown and reconciliation**: `ColumbusController` terminates only the recorded provider resource ID, verifies pod absence by exact ID, reconciles actual spend into `budget_ledger.json`, and removes the intent file.

## Runtime Locations

| Component | Default Path / Endpoint | Purpose |
| --- | --- | --- |
| State root | `/var/lib/diffuser-columbus` (`DIFFUSER_COLUMBUS_STATE_DIR`) | Holds ledger, approvals, intents, and staged artifacts |
| Budget ledger | `<state_dir>/budget_ledger.json` + `.budget.lock` | `flock`-serialized cumulative USD cap (`$6.88` default) and active reservations |
| Approval queue | `<state_dir>/approvals/` | Single-use `0600` tickets bound to spec SHA-256 |
| RunPod API key | `~/.config/columbus/runpod_api_key` (`COLUMBUS_RUNPOD_KEY_FILE`) | Per-request `0600` key file (rotatable without restarting worker) |
| RunPod APIs | `https://api.runpod.io/graphql`, `https://api.runpod.ai/v2` | Stdlib HTTPS with `4 MiB` response cap and `300`-byte bounded error reads |

## Guardrails and Operator CLI

- `columbus_ctl.py status`: Read-only snapshot of RunPod balance, owned pods, pending approvals, and ledger headroom.
- `columbus_ctl.py tickets --status pending_approval`: List queued approval tickets.
- `columbus_ctl.py approve <ticket_id>` / `reject <ticket_id>`: Authorize or reject a staged job.
- `columbus_ctl.py budget`: Print cumulative spend, active reservations, and remaining cap.
- `columbus_ctl.py reap [--dry-run]`: Reconcile dead-PID custody intents by recorded provider ID and exact pod name (or serverless endpoint + job ID).
- `columbus_ctl.py park` / `unpark` / `clear-quarantine`: Pause new allocations or clear lane quarantine after manual verification.

## Common Failure Modes

- **Approval missing, expired, or spec mismatch**: Execution refuses fail-closed if no matching `approved` ticket exists for `canonical_spec_hash(spec)` or if `approval_ttl` (default `1800s`) has elapsed.
- **Budget cap or balance floor refusal**: Requests exceeding remaining `budget_cap_usd`, `max_usd_per_job` (default `$2.00`), or dropping live RunPod balance below `min_balance_floor_usd` (`$0.25`) are rejected before any cloud call.
- **Transient GPU capacity exhaustion**: Provider responses matching capacity markers (`insufficient capacity`, `no available gpu`, etc.) trigger bounded retry or clean refusal without leaking reservations.
- **Lane quarantine on ambiguous teardown**: If provider teardown fails or absence cannot be verified by exact resource ID, Columbus quarantines the lane and blocks new allocations until the operator verifies provider state and runs `columbus_ctl.py clear-quarantine`.
- **Intent without recorded provider ID**: `columbus_ctl.py reap` retains intents that crashed before receiving a provider ID for manual owner inspection rather than guessing by pod name.
