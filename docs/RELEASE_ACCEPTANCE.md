# Distribution acceptance and release handoff — test plan

Status: NOT RUN on actual release artifacts. This is a test plan for the distribution and onboarding teams, not a release approval or substitute for Core certification. Do not execute against production. Use disposable Linux hosts, separate test accounts, synthetic content, private credentials, isolated storage, and an approved release record.

## A. Admission and exact candidates

The release owner must supply the final version, tag, Core revision, independently authenticated descriptor SHA-256, authorized signer/issuer, current approval/revocation status, six immutable image digests and the separate approved CLI archive digest and provenance. Verify stable versus prerelease policy, durable asset URLs, immutable bytes, signatures, build evidence, supported OS/runtime versions, disk/memory and deployment configuration. The release record must identify which artifact inventory and installer/CLI revisions are approved. Never infer approval from a Git tag, CI success or unsigned checksum.

At the 2026-12-02 inspection, Core PR #246 head was `32eafda0399baa9ba8ba63ce19ca1f2a0d0c7ebc` (unmerged), Installer PR #2 head `2e253e5acbdfee385ff1f2080092468d89232e9d`, CLI PR #2 head `2a1423e84aa5e136974cd565aae7249664b88fca`. The latter two passed candidate CI but lack independent review and merge approval. Core releases inspected did not contain the signed distribution assets. These references are observations, not approved release identities; recheck before testing.

## B. Blocking handoffs to Core owner

| ID | Observed candidate limitation | Required acceptance evidence |
| --- | --- | --- |
| DIST-H01 | [Publisher workflow](https://github.com/vibress/vibress/blob/32eafda0399baa9ba8ba63ce19ca1f2a0d0c7ebc/.github/workflows/ghcr-publish.yml#L180-L206) builds and signs assets in runner temporary storage; no durable asset upload in this workflow. | Approved release delivery of descriptor, .sig, .pem, archive and SHA256SUMS; verify exact downloaded bytes and actual signer. |
| DIST-H02 | Existing descriptor does not bind a CLI archive. [CLI entrypoint](https://github.com/vibress/vibress/blob/32eafda0399baa9ba8ba63ce19ca1f2a0d0c7ebc/packages/cli/src/cli.ts#L343) compares a file URL against a path-derived string. | Approved CLI archive identity/provenance; genuine version JSON on both ordinary and spaced paths; no false success. |
| DIST-H03 | Publisher copies only seven files; [backup.sh](https://github.com/vibress/vibress/blob/32eafda0399baa9ba8ba63ce19ca1f2a0d0c7ebc/scripts/backup.sh#L451) and [restore.sh](https://github.com/vibress/vibress/blob/32eafda0399baa9ba8ba63ce19ca1f2a0d0c7ebc/scripts/restore.sh#L759) invoke S3 helpers using pnpm/tsx; helpers/runtime dependencies are not included in that bundle inventory. | Define the supported storage/backup scope and supply/test all needed runtime artifacts. Prove local recovery and S3 recovery separately if advertised. No source checkout or host build tools silently required by the binary workflow. |
| DIST-H04 | [Core install.sh](https://github.com/vibress/vibress/blob/32eafda0399baa9ba8ba63ce19ca1f2a0d0c7ebc/scripts/install.sh#L198-L285) extracts the bundle, creates configuration and can rewrite image digest settings before its dry-run return. | Establish explicit dry-run mutation contract and verify it on an empty disposable directory. Never use dry-run against existing production configuration as a read-only probe. Demonstrate safe extraction, repeat install and failure recovery. |

These are source-inspection findings; do not claim they have been reproduced in a deployed release. Core owns remediation. Any changed bundle inventory must be reviewed with Installer's strict seven-file bootstrap contract, rather than bypassing its checks.

## C. Execution matrix

Run every applicable case on native Linux AMD64 and ARM64 using the exact approved distribution artifacts and supported Docker/Compose versions. Confirm the documented minimum sizing and host packages against the approved release. Record independently for each architecture; an emulated run is supplementary only. Run fresh-install cases without a Core source checkout or pnpm/compiler; Node is only required for the separately approved CLI. Verify setup with actual admin and public/member routes, not only Docker process state.

| Case | Procedure and expected evidence |
| --- | --- |
| A01 Host preflight | Supported clean host passes; missing tool, unreachable Docker, low disk/memory and unsupported architecture fail before download. Existing installation/configuration unchanged by preflight. |
| A02 Release trust | Real keyless Cosign verification using approved identity/issuer. Reject wrong source revision, descriptor digest, archive digest, missing/invalid signature and unapproved version before execution. Test approval revocation using authoritative decision procedure. |
| A03 Bootstrap handoff | Unified preparation produces a private final directory, verified archive, checksum list and bootstrap script. Reject malformed, oversized, unexpected or unsafe members with separately signed test fixtures; no production signing keys used for fault injection. No installer execution or target modification by preparation. |
| A04 Fresh install | Execute only reviewed release-specific Core instructions with explicit version, bundle, directory, HTTPS origin and signature verification. Record database initialization, migration completion, six pinned component digests, readiness and gateway routing. Check actual container architecture, not just manifest labels. |
| A05 Onboarding | Complete first-admin setup once; reject repeated setup/token reuse, unauthenticated privileged requests and unauthorized cross-publication access. Publish synthetic English/Arabic content, upload media and verify public/admin/member navigation, TLS and RTL. |
| A06 Repeat & recovery | Repeat same-version install according to approved contract. Verify preservation of data, secrets and configuration, no duplicate setup, lock handling and recoverability after interruption or failed migration. Verify actual service/data state before retry. |
| A07 CLI packaging | Build only in authorized release pipeline; verify separately bound approved digest and exact revision. Stage private archive; run smoke version JSON on ordinary and spaced paths; reject wrong pin, silent exit and tampered files. Do not activate on failure. |
| A08 CLI operation | Select the verified CLI using reviewed lifecycle tooling; use explicit disposable deployment path. Verify version/help/doctor/status/logs, stop/start/restart and configuration validation, confirmations, concurrent locks and secret masking. Verify actual version switching and rollback without changing deployment data. |
| A09 Backup & restore | Create approved authenticated backups with database and content; restore into a separate isolated deployment. Compare content/media hashes, identity and permission denials, migration/schema and health. Reject corrupted/missing signatures without destructive effects. Test S3 separately if supported; never treat database-only backup as full-site recovery. |
| A10 Upgrade | Use only explicitly approved source and target versions, migration sequence, quiescence and backup procedure. Verify data preservation, roles, version metadata, image digests, old content and public contracts. Test failed migration/interruption and documented recovery; CLI rollback or image rollback alone is not DB rollback. |
| A11 Uninstall | Test only disposable deployment; default removal must preserve documented data/volumes. Verify destructive operations require explicit confirmation. Recover using documented procedure and separate verified backups. |
| A12 Documentation | Reproduce supported commands from a clean checkout of the released documentation; match stable version and approved links, show prerequisites and limits. Review English/Arabic, RTL, responsive and keyboard behavior. Do not advertise one-command install, CLI download or public activation before applicable tests pass. |

## D. Evidence record (one case per architecture)

Use these fields in a private evidence record; publish only redacted summaries:

- Case ID, exact Core/Installer/CLI/docs revisions, release approval reference, tested artifact and descriptor SHA-256, signer verification result, OCI image digests.
- Native architecture, OS release, Docker/Compose/Node/Python/Cosign versions as applicable, storage provider and supported sizing.
- Preconditions, reviewed commands with sensitive arguments redacted, timestamps, exit codes, observed outcomes, negative assertions, before/after data integrity checks, retained evidence location and SHA-256.
- Result: NOT_RUN, PASS, FAIL or NOT_APPLICABLE. NOT_APPLICABLE requires written scope rationale and reviewer agreement; it is not PASS. Record limitations, remediation issue, independent reviewer and owner decision. Bind evidence to the actual tested revision and artifacts.

## E. Decision

No case is marked PASS by this document. A green fixture CI, successful preparation, version probe or healthy container does not establish production readiness. Core owns release certification and migration/restore evidence; ecosystem owner owns onboarding acceptance. Preserve release holds, license decisions, independent review, and explicit merge authorization for new PRs. Site launch and publication are separate owner-authorized operations.

[العربية](RELEASE_ACCEPTANCE.ar.md)
