# Security Policy

## Reporting a Vulnerability

Please **do not** open a public GitHub issue or pull request for a security vulnerability.

Report vulnerabilities privately using either option:

1. **GitHub Private Vulnerability Reporting:** [Open a private advisory](https://github.com/securai-dev/securai/security/advisories/new) (`Security` → `Advisories` → `Report a vulnerability`).
2. **Email:** Send details to **mtmyunusemrehalil@gmail.com**.

## What to Include

- Affected module(s) and version or commit SHA.
- Affected target platform(s) (Android, JVM, iOS, macOS, Linux, Windows, watchOS, tvOS, JS, WasmJS).
- Minimal steps to reproduce and expected versus actual behavior.
- Security impact assessment, if known.

**Do not include real PII, live credentials, or production secrets** in reports. Use synthetic test values only.

## Response Expectations

- **Initial acknowledgment:** Target within 72 hours.
- **Triage & remediation:** Prioritized by severity, with progress updates shared privately on the advisory or email thread.
- **Disclosure:** Coordinated disclosure once a fix is available.

## Scope

### In Scope

- Deterministic detection or redaction bypasses in `securai-pii`, `securai-secrets`, or `securai-core` Unicode scanning.
- ReDoS or resource-exhaustion issues in scanners, normalizers, or HTTP body decoding.
- Raw PII, secrets, or untrusted payload leaks in `SecuraiLogger`, `toString()`, findings, or exception messages.
- Vault placeholder tag-injection or restoration flaws in `securai-pii`.
- SHA-256 weight integrity check bypasses in `securai-prompt-guard`.

### Out of Scope

- Inherent statistical precision or recall limits of ML models within documented evaluation bounds.
- Using Securai as a substitute for TLS/mTLS, authentication, authorization, WAFs, Trusted Types, CSP, or contextual output encoding.
