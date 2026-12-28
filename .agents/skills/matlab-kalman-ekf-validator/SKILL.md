---
name: matlab-kalman-ekf-validator
description: "Extended Kalman Filter (EKF) Observability & Innovation Checker. Use when the user asks to automate extended kalman filter (ekf) observability & innovation checker, run matlab simulink workflows (matlab.engine, trackingEKF, obsv), or generate validated engineering outputs (ekf_diagnostics.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: matlab_simulink
  author: hmp30072003-byte
  version: "1.0.0"
---

# Extended Kalman Filter (EKF) Observability & Innovation Checker

## Purpose
Sensor-fusion EKFs diverge in edge operating regimes when Q/R covariance tuning violates innovation whiteness or observability.

## Engineering Context
Checks observability rank, innovation Normalized Estimation Error Squared (NEES/NIS), and covariance positive-definiteness.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `validate_ekf_filter.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/validate_ekf_filter.py`

| Flag | Description |
| --- | --- |
| `--model-json` | CLI parameter for `validate_ekf_filter.py` |
| `--trace-csv` | CLI parameter for `validate_ekf_filter.py` |
| `--dry-run` | CLI parameter for `validate_ekf_filter.py` |
| `--output` | CLI parameter for `validate_ekf_filter.py` |

Example invocation:
```bash
python .agents/skills/matlab-kalman-ekf-validator/scripts/validate_ekf_filter.py --input .agents/skills/matlab-kalman-ekf-validator/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `ekf_diagnostics.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
