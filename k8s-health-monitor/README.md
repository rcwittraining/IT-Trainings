# Kubernetes Cluster Health Monitor (Python) — RCW IT Training

**Showcase Page:** `https://www.rcwittraining.in/k8s-health-monitor/`

A zero-dependency Python 3 SRE script (`k8s_health_monitor.py`) that audits Kubernetes cluster health using `kubectl` JSON output (or `--demo` synthetic data) and generates:

1. Colorized CLI summary table
2. Self-contained HTML dashboard report (`--html`)
3. Structured JSON report (`--json`)
4. Automation-friendly exit codes (`0` = HEALTHY, `1` = DEGRADED, `2` = CRITICAL)

## Security & Password Protection

The plaintext Python script is **not** stored in this public repository. It is distributed in two password-protected forms on the showcase page:

- **In-browser AES-256-GCM Vault** (PBKDF2-HMAC-SHA256, 200,000 iterations) — decrypted client-side via Web Crypto API for direct `.py` download or clipboard copy.
- **Password-protected archive:** `k8s_health_monitor.zip`.

Contact RCW IT Training for the access password if you are enrolled or participating in a lab session.
