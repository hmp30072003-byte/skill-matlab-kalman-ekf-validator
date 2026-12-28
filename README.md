# Extended Kalman Filter (EKF) Observability & Innovation Checker

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**MATLAB SIMULINK** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Sensor-fusion EKFs diverge in edge operating regimes when Q/R covariance tuning violates innovation whiteness or observability.

## Engineering Context
Checks observability rank, innovation Normalized Estimation Error Squared (NEES/NIS), and covariance positive-definiteness.

Key integrated APIs and concepts:
- `matlab.engine`
- `trackingEKF`
- `obsv`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/matlab-kalman-ekf-validator/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/validate_ekf_filter.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (matlab.engine, trackingEKF)"]
    M --> O["Structured Artifacts (ekf_diagnostics.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/matlab-kalman-ekf-validator` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/matlab-kalman-ekf-validator ~/.gemini/antigravity/skills/matlab-kalman-ekf-validator
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/matlab-kalman-ekf-validator .claude/skills/matlab-kalman-ekf-validator
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/matlab-kalman-ekf-validator ~/.codex/skills/matlab-kalman-ekf-validator
```

## Usage Example

```bash
python .agents/skills/matlab-kalman-ekf-validator/scripts/validate_ekf_filter.py --input .agents/skills/matlab-kalman-ekf-validator/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/matlab-kalman-ekf-validator/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/matlab-kalman-ekf-validator/scripts/validate_ekf_filter.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/matlab-kalman-ekf-validator/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/matlab-kalman-ekf-validator/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
