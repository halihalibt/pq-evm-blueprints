# lean-preflight CI

Smoke check for the Lean 4.36.0 preflight tool in `ci/lean_preflight.py`.
The workflow runs `check` on `ci/bundle.json` (a dependency-free sample
bundle) and reports canonical size, export size and proof-node count
against the protocol limits. Read-only permissions, no secrets.
