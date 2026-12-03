# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.1] — 2026-12-03

### Fixed

- `matchQuery` no longer treats a claims path element that names an `Object.prototype` member (`constructor`, `__proto__`, `toString`, …) as present when the credential does not have that key. Claim path resolution now selects own keys only, as OpenID4VP 1.0 §7.1.1 requires. Before, a query for such a claim matched a credential that lacked it.

## [0.2.0] — 2026-04-24

### Changed (BREAKING)

- `matchQuery` now surfaces the specific `UnmatchedReason` (`format_mismatch`, `vct_mismatch`, `doctype_mismatch`, `missing_claims`, `value_mismatch`, `trusted_authority_mismatch`) for every unmatched entry instead of collapsing every failure to `'no_credential_found'`. `'no_credential_found'` is now reserved for the case where the credential list passed to `matchQuery` is empty.
- Migration: callers asserting `reason === 'no_credential_found'` on non-empty credential inputs should assert on the specific reason (see the union above) or on `!match.satisfied`.

## [0.1.1] — 2026-04-19

### Changed

- First release published via npm Trusted Publishing with OIDC provenance.
- No code changes from 0.1.0.

## [0.1.0] — 2026-04-18

### Added

- Initial release.
- `validateQuery(input)` — DCQL query shape validation with structured `DcqlValidationError` (code + JSON-pointer path).
- `matchQuery(query, credentials)` — format-agnostic credential matching including `claim_sets`, `credential_sets`, `trusted_authorities`, and `multiple: true`.
- `buildSubmission(query, result)` — spec-shaped `{ queryId: credentialId | credentialId[] }` map construction.
- Full type exports: `DcqlQuery`, `CredentialQuery`, `ClaimsQuery`, `CredentialSetQuery`, `TrustedAuthoritiesQuery`, `DecodedCredential`, `DcqlMatchResult`, `DcqlSubmission`.
- Error classes: `DcqlValidationError`, `DcqlMatchError`.
- Interop test vectors from OpenID4VP 1.0 spec and the OpenWallet Foundation Animo reference suite.
- Coverage enforcement at ≥95% lines / ≥90% branches.

[0.2.1]: https://github.com/openeudi/dcql/releases/tag/v0.2.1
[0.2.0]: https://github.com/openeudi/dcql/releases/tag/v0.2.0
[0.1.1]: https://github.com/openeudi/dcql/releases/tag/v0.1.1
[0.1.0]: https://github.com/openeudi/dcql/releases/tag/v0.1.0
