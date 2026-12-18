# 03. CI/CD DevSecOps Pipeline (Fail-Fast Security Gates)

## Objective
Implement a Fail-Fast GitLab CI/CD pipeline template that automatically blocks vulnerable code or leaked credentials before reaching the build stage.

## Security Gates Implemented
- **Secret Detection (`gitleaks`):** Scans source code (`--no-git --exit-code 1`) for hardcoded API keys, tokens, and credentials, respecting built-in allowlists for documentation examples.
- **Static Application Security Testing (`semgrep`):** Runs automated SAST rulesets (`--config=auto --error`) to catch injection flaws and insecure coding patterns early.
- **Fail-Fast Enforcement:** The `build` stage is strictly gated behind the `security` stage; any `HIGH`/`CRITICAL` finding or secret leak immediately aborts the pipeline.

## Verification
```text
\$ docker run --rm -v "\$(pwd):/repo" zricethezav/gitleaks:latest detect --source /repo --no-git --verbose --exit-code 1
Finding: AWS_SECRET_KEY="AKIA****************"
RuleID: aws-access-token
WARN leaks found: 1
```
