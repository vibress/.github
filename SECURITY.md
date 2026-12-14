# Security Policy

The Vibress project takes the security and integrity of the platform and its ecosystem repositories seriously. This document provides organization-wide security reporting defaults for repositories in the `vibress` organization that do not define a repository-specific `SECURITY.md`.

## Reporting a Vulnerability

**Please do NOT report security vulnerabilities, exposed secrets, private keys, or exploitable details in public GitHub issues, discussions, or pull requests.**

### Responsible Private Disclosure

1. **GitHub Private Security Advisory (Preferred):**
   Report vulnerabilities privately using [GitHub Security Advisories on `vibress/vibress`](https://github.com/vibress/vibress/security/advisories/new) (or the affected repository's **Security -> Advisories -> New draft security advisory** form when enabled).
2. **Fallback Contact:**
   If GitHub Private Security Advisories are unavailable, contact the repository maintainers through private GitHub repository security contacts.

### What to Include

- The affected repository, component, and exact version or commit revision.
- A clear description of the vulnerability and potential security impact.
- Safe, minimal reproduction steps or Proof-of-Concept (without real production secrets or customer data).
- Suggested mitigations, if known.

## Supported Versions & Scope

- **Vibress Core (`vibress/vibress`):** Follow the authoritative supported-version table, response process, and operator security guidelines in [`vibress/vibress/SECURITY.md`](https://github.com/vibress/vibress/blob/main/SECURITY.md).
- **Ecosystem & Foundation Repositories:** Repositories marked as foundation, draft, or release-gated do not carry a separate supported release or standalone response SLA until explicitly released and authorized by the Project Owner.

## Coordinated Disclosure

Security fixes are developed privately, verified against regression and security tests, and disclosed in coordination with the affected Core or ecosystem release.
