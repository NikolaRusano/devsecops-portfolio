# 02. Docker Container Security & Trivy Vulnerability Scanning

## Objective
Build a hardened, minimal container image following CIS Docker Benchmark principles and verify zero `HIGH` or `CRITICAL` vulnerabilities using Aqua Trivy.

## Security Controls Applied
- **Minimal Base Image:** `alpine:3.20` (reduces attack surface to 14 core packages).
- **Patch Management:** `apk update && apk upgrade --no-cache` (applies latest security patches without leaving package manager cache).
- **Principle of Least Privilege (Non-Root):** Created dedicated system group (`appgroup`) and non-root user (`appuser`), enforced via `USER appuser`.

## Verification & Trivy Scan Output
```text
\$ docker run --rm hardened-alpine:1.0
Running securely as appuser

\$ docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image --exit-code 1 --severity HIGH,CRITICAL hardened-alpine:1.0
Target: hardened-alpine:1.0 (alpine 3.20.10)
Vulnerabilities: 0 (Clean)
```
