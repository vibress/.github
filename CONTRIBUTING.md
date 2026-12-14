# Contributing to Vibress

Thank you for contributing to the `vibress` organization. This document provides organization-wide contribution defaults for repositories that do not define a repository-specific `CONTRIBUTING.md`.

## Repository Scope & Architecture Boundaries

Before opening a pull request, review [ecosystem responsibilities and handoffs](docs/ECOSYSTEM.md) and the target repository's `README.md`:

- **Core (`vibress/vibress`)** is the authoritative owner of runtime services, security primitives, database schema/migrations, public APIs, runtime locale dictionaries (`packages/i18n`), and release builds.
- **Ecosystem repositories** (`docs`, `translations`, `themes`, `plugins`, `examples`, `cli`, `installer`, `website`, `studio`, `lms`, `marketplace`, `helm-charts`) own their declared boundaries and must not duplicate Core security/runtime logic or depend on private Core internals.
- Keep changes focused on a single branch and reviewable in scope.

## Engineering & Quality Standards

- **Validation & evidence:** Run the repository's local unit, lint, typecheck, and integration checks before opening a PR. Record exact commands, candidate commit/revision, and actual results. State any unverified items explicitly.
- **Security & secrets:** Never commit `.env` files, tokens, credentials, private keys, or production data. Validate untrusted inputs and fail closed.
- **Multilingual, Arabic/RTL & Accessibility:** For user-facing UI, documentation, or localization changes, verify both English and Arabic (when applicable), RTL layout/directionality, Unicode/bidi safety, keyboard navigation, and accessible semantics.
- **Compatibility:** Preserve public contracts, schemas, and versioned APIs. Document any compatibility implications.

## Publication Freeze & Governance Holds

- **No unauthorized publication or deployment:** A pull request, green CI workflow, or public repository does not authorize package publication, container publication, site deployment, release tagging, or license adoption. Those actions require explicit Project Owner authorization.
- **No fabricated claims:** Do not advertise unreleased download URLs, package names, install commands, external certifications, or unverified compatibility claims.
- **Independent review:** High-risk changes and release candidates require independent review and verification prior to merge.

For Core-specific development setup and workflows, see [`vibress/vibress/CONTRIBUTING.md`](https://github.com/vibress/vibress/blob/main/CONTRIBUTING.md).
