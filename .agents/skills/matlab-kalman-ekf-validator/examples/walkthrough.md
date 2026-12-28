# Prompt Walkthrough: Extended Kalman Filter (EKF) Observability & Innovation Checker

## Example User Prompt
> "Use `matlab-kalman-ekf-validator` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `matlab-kalman-ekf-validator` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/matlab-kalman-ekf-validator/scripts/validate_ekf_filter.py --input .agents/skills/matlab-kalman-ekf-validator/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
