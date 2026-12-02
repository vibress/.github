# Vibress ecosystem integration

This document defines ownership and handoffs; it is not a release decision.

| Repository | Owns | Must not duplicate |
| --- | --- | --- |
| [Core](https://github.com/vibress/vibress) | Runtime, security, database, migrations, public APIs, authoritative release build and verification | Other ecosystem projects |
| [Studio](https://github.com/vibress/studio) | Editor and content contracts | Host runtime authorization |
| [LMS](https://github.com/vibress/lms) | Learning platform and explicitly approved host integration | Core permissions |
| [Website](https://github.com/vibress/website) | Public product information and verified entrypoints | Release authority |
| [Docs](https://github.com/vibress/docs) | Versioned, bilingual operator/developer guidance | Unverified commands |
| [Installer](https://github.com/vibress/installer) | Installation preparation and onboarding | Core installation, migration, or signature bypass |
| [CLI](https://github.com/vibress/cli) | Packaging, staging and selection of Core-built CLI | Operational business logic |
| [Themes](https://github.com/vibress/themes) | Editorial catalog and theme review | Core theme runtime |
| [Plugins](https://github.com/vibress/plugins) | SDK-based catalog and review | Core execution and authorization |
| [Examples](https://github.com/vibress/examples) | Public-contract integration examples | Private implementation imports |
| [Translations](https://github.com/vibress/translations) | Translation contributions and structural lint | Runtime locale registry |
| [Helm Charts](https://github.com/vibress/helm-charts) | Kubernetes planning and future verified distribution | Unapproved deployment assumptions |
| [Marketplace](https://github.com/vibress/marketplace) | Review-only extension index and future approved discovery | Runtime installation, permissions, or payment decisions |

## Handoff sequence

1. Core release owner confirms exact authorized source revision, immutable artifacts, signing identity and trust, architecture evidence, backup/restore and supported upgrade path. Keep prereleases and stable releases distinct.
2. Installer and CLI validate actual approved artifacts on clean supported hosts, without assuming candidate commits or unsigned checksums are authorization. Coordinate any additive release metadata with Core. No source build is advertised as the supported binary-distribution workflow.
3. Docs and Website update version-specific guidance only after verifying the actual commands, endpoints and artifact links. Check both Arabic and English, RTL and accessibility. Do not advertise a mutable script download or unavailable package.
4. Themes and Plugins retain exact source/artifact and Core revision evidence, including isolation, capabilities, rights, localization, failure and lifecycle checks. Marketplace consumes reviewed snapshots only; no candidate automatically becomes installable.
5. Kubernetes distribution requires separate agreement and real cluster validation, including secret separation, persistence, migration ordering, networking, restore and upgrade behavior. Compose remains the current release reference.
6. Before each merge and release, check exact candidate CI, independent review, compatibility and authorization. A green fixture workflow is not production certification. Record explicit owner decisions; do not auto-publish from a draft PR.

## Review evidence

Retain repository, revision, artifact digest, test commands/results, CI run IDs, limitations and review decisions. Retain source/license notices; keep secrets and private data out of public reports. All repositories use their own SECURITY and CONTRIBUTING guidance. Coordinate advisories across affected projects and do not disclose exploitable details in public issues.

No cross-repository automatic deployment, package publishing, credential sharing, or release approval is authorized by this document.

[العربية](ECOSYSTEM.ar.md)

See [distribution acceptance and release handoff](RELEASE_ACCEPTANCE.md) for the executable test plan and outstanding Core dependencies. No production approval is implied.
