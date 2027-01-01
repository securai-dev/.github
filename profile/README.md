# Securai

On-device and server-side AI & application security guardrails for Kotlin Multiplatform.

Securai provides pure-Kotlin-first, modular guardrails that protect untrusted text flowing into and out of Kotlin applications — without native dependencies or mandatory cloud calls.

## Toolkit Overview

- **`securai-core`**: Shared guardrail seams, policy, zero-leak logger, UTF-8 byte guards, and code-point Unicode smuggling scanner.
- **`securai-pii`**: Deterministic PII detection (Luhn credit cards, Mod-97 IBAN, emails, phones, IPs, custom recognizers) and a reversible placeholder Vault with tag-injection escaping and streaming restore.
- **`securai-secrets`**: Two-stage deterministic secret scanner (keyword prefilter, portable ReDoS-safe regex, Shannon entropy, allowlists/stopwords).
- **`securai-prompt-guard`**: Unicode smuggling pre-checks and optional hybrid sliding-window prompt-injection classifier using SHA-256-checked external weights.
- **`securai-ktor-client` & `securai-ktor-server`**: Ktor Client hooks and route-scoped Ktor Server plugins.
- **`securai-koog`**: Integration adapter for JetBrains Koog (`ModerationResult`, `PromptExecutor` decorator, and `AIAgentFeature`). Applications using Llamatik call the core and engine modules directly from `commonMain`.

## Links

- **Flagship Repository:** [securai-dev/securai](https://github.com/securai-dev/securai)
- **Model Weights & Model Cards:** [huggingface.co/securai-dev](https://huggingface.co/securai-dev)
- **Maven Central Namespace:** `io.github.securai-dev`
- **License:** Apache License 2.0
- **Community:** [Code of Conduct](https://github.com/securai-dev/.github/blob/main/CODE_OF_CONDUCT.md) | [Security Policy](https://github.com/securai-dev/.github/blob/main/SECURITY.md)

---

> Securai is an independent open-source project and is not affiliated with, endorsed by, or sponsored by JetBrains s.r.o. or the Kotlin Foundation.
