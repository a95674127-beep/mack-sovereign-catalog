# MACK Sovereign Product Catalog (Gen 2)

[![Package Verification & Doc Consistency](https://github.com/a95674127-beep/mack-sovereign-catalog/actions/workflows/verify.yml/badge.svg)](https://github.com/a95674127-beep/mack-sovereign-catalog/actions/workflows/verify.yml)

**Publisher:** Allen Mack

This repository holds the product index, licensing schedule, and SHA-256 checksums for the MACK software products listed below.

**Status:** Pre-revenue. No independent security audit, appraisal, or third-party certification has been completed for any product. See [**PRICING.md**](./PRICING.md) for licensing terms and what is not claimed.

---

> 💰 **Licensing:** Offer tiers and terms are in [**PRICING.md**](./PRICING.md).

> 🔍 **Verification:** To check the package checksums, see [`checksums.sha256`](./checksums.sha256) and [**VERIFICATION.md**](./VERIFICATION.md).

## Catalog Index

| ID | Product | Package | SHA-256 |
| :--- | :--- | :--- | :--- |
| **MACK-01** | Aegis-Seal cryptographic sealing engine | `aegis-seal-main.zip` | `f124e8c30c435610620bd9909388ae6dbee1e075dedf57e72756391f45d3cca1` |
| **MACK-02** | AI Infinity Force One vault engine | `ai-infinity-force-one-vault-main.zip` | `76fa4ccbd76051b06e89d19db68e4375a2036406b62d0eda0576a46ee72ef806` |
| **MACK-04** | Gen 2 MACK-Stack enclave substrate | `Gen2-Mack-Stack-main.zip` | `2083a57a594f72f4a0a0624bb67067c210f11cbc49d637c8eaf9f17307e76481` |
| **MACK-05** | SF-ITES smart-flow pump controller | `smart-flow-pump-system-main.zip` | `e8ac792a6ffd441625159d04a2b9634fc5208cd61f9aa21fd9d9f74b4d6dfc0f` |

---

## MACK-01 Aegis-Seal

Rust library and CLI for Ed25519 signing, streaming SHA-256 hashing, a checkpointed hash-chained ledger, and a secret scanner. Uses `#![forbid(unsafe_code)]` and zeroizes keys on drop. Licensed under Apache-2.0.

- **Archive:** 37,481 bytes, `aegis-seal-main.zip`
- **Limitations:** not independently audited.

## MACK-02 AI Infinity Force One

Vault and sandboxed-execution engine built on Landlock and seccomp, with a YARA-X scanning path and a hash-chained ledger. Rust with a web UI.

- **Archive:** 376,603 bytes, `ai-infinity-force-one-vault-main.zip`
- **Limitations:** not independently audited. Tests run in CI; see the repository.

## MACK-04 Gen 2 MACK-Stack

Rust enclave runtime with a sandboxed proxy, FROST threshold signing, and content-disarm code. The Linux sandbox (Landlock and seccomp) is Linux-only; on other platforms the proxy refuses to run.

- **Archive:** 266,205 bytes, `Gen2-Mack-Stack-main.zip`
- **Limitations:** not independently audited. Some features described in the design docs are partial; see the repository's ARCHITECTURE and README for current scope. Not certified for any government or regulatory use.

## MACK-05 SF-ITES Smart-Flow Pump Controller

Pump-protection controller: ESP32 firmware for relay cutoff and signed telemetry, plus a Raspberry Pi gateway with a local dashboard. Hardware validation is pending.

- **Archive:** 80,578 bytes, `smart-flow-pump-system-main.zip`
- **Limitations:** not tested on field hardware. Not certified or field-ready. The dashboard has no authentication and should stay on loopback or behind an SSH tunnel.

---

## Quickstart: Verify Checksums

```bash
git clone https://github.com/a95674127-beep/mack-sovereign-catalog.git
cd mack-sovereign-catalog
sha256sum -c checksums.sha256
```

For platform-specific commands, see [**VERIFICATION.md**](./VERIFICATION.md).
