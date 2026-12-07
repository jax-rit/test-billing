# test-billing

Lightweight GitHub Actions workflows for testing **Actions minutes** and **Actions storage** billing.

All workflows are **manual only** (`workflow_dispatch`) — nothing runs on push, PR, or a schedule.
To run one: go to the repo's **Actions** tab → pick a workflow on the left → **Run workflow** → choose inputs → **Run workflow**.

> **Note:** Actions on **public** repos are free on GitHub-hosted runners. To see charges/usage, run these in a **private** repo (usage counts against your plan's included minutes/storage first).

## Workflows

| Workflow | What it does | Bills against | Approx. cost |
|---|---|---|---|
| **01 - Minutes: Linux runner** | Starts one `ubuntu-latest` job and sleeps for a chosen time (10–300 s). | Actions minutes (1x) | 1–5 Linux minutes per run |
| **02 - Minutes: Multi-OS multipliers** | Runs a short sleep job on Linux, Windows, and/or macOS (checkboxes; only Linux is on by default). Use it to see OS minute multipliers on the bill. | Actions minutes (Linux 1x, Windows 2x, macOS 10x) | ~1 min per OS selected (macOS bills ≈10x) |
| **03 - Storage: Upload artifact** | Generates a file of random data (1–100 MB, default 1 MB) and uploads it as an artifact named `billing-test-<size>MB-run<N>` with a short retention (default 1 day). | Actions storage (artifacts) + ~1 Linux minute | Very small; storage is billed in GB-hours |
| **04 - Storage: Create cache entry** | Generates random data (1–100 MB) and saves it to the Actions cache with a unique `billing-test-*` key. | Actions cache storage + ~1 Linux minute | Very small; caches beyond the free 10 GB per repo may be billed |
| **05 - Cleanup: Delete test artifacts and caches** | Deletes every artifact and cache whose name/key starts with `billing-test-`, so test storage stops accruing. | ~1 Linux minute | Negligible |

## Safety / cost controls

- Every job has a `timeout-minutes` limit (5–10 min) so nothing can run away.
- Inputs are dropdowns with fixed, small values — no free-text sizes or durations.
- Random (incompressible) data is used so the stored size matches the size you choose.
- Artifacts default to a 1-day retention; run workflow 05 to remove test storage right away.
- Minutes are billed per job, rounded **up** to the whole minute.

## Suggested test plan

1. Run **01** once with `60` seconds → expect ~1 Linux minute in usage.
2. Run **02** with Windows checked → expect ~1 Linux + ~2 Windows-equivalent minutes.
3. Run **03** with `10` MB → artifact appears on the run summary page and in storage usage.
4. Run **04** with `10` MB → cache appears under **Actions → Caches**.
5. Check **Settings → Billing and plans** (or org billing) → Actions usage. Usage reports can lag several hours.
6. Run **05** to clean up test artifacts and caches.
