# WBF Conformance Suite – Release Notes

## 0.2.0 (canonical 36-fixture baseline, approved, not tagged)

Contents: 36 fixtures. The committed baseline has 33. Three fixtures were added.

| Change | Detail |
|---|---|
| Added AUTH-005 | Caller lacks the permission declared by the business function. Expected: `authorization_failure`, logic not invoked, reason `denied` |
| Added AUTH-006 | Caller holds the declared permission. Expected: `success`, logic invoked, reason `allowed` |
| Added VAL-010 | A required rule with no field fails closed with `WBF.VALIDATION.INVALID_RULE`. Normalized `field` is `null` |
| Input model | New authorization mode `permission`, using the function's declared `permissions` and the caller's `callerPermissions` |
| Normalization | A6.5 clarified. An omitted field normalizes to `null`. An explicit empty string is unspecified until a fixture defines it |

Version: `suiteVersion` is `0.2.0` in `suite.json` and all six fixture-collection files. The Platform Owner approved this version for the canonical baseline (WBF-12G). Tag `conformance-v0.2.0` is pending the release stage. The commit SHA is recorded in the tag annotation and in the runtime CI pin, not in this file, because this file is part of the digest set. The change to `0.2.0` is proposed and awaits Platform Owner approval (CROSS_RUNTIME_CONFORMANCE.md section 10). The adapters in both runtimes support the new mode in uncommitted changes.

Verification in the working tree (required mode): all 36 fixtures pass in both runtimes. Laravel and Node each report 41 conformance tests, including the suite integrity test and the negative-path checks.

## 0.1.0 (baseline, prepared 2026-11-01, not tagged)

> Retired. The reference `conformance-v0.1.0` will not be created. This section is the historical 33-fixture record.

**Tag:** `conformance-v0.1.0` is **not created**. Creating it is not yet authorized. It should point at the Core commit that contains this directory as reviewed. Runtime CI is pinned to that tag (ADR-0008) and stays inactive until it exists.

### Contents

| Contract | File | Fixtures | Decisions / specs |
|---|---|---|---|
| Validation | `fixtures/validation.json` | VAL-001 … VAL-009 (9) | D2, ADR-0007 |
| Workflow | `fixtures/workflow.json` | WF-001 … WF-010 (10) | D8, WBF-SPEC-0007 |
| Business Function | `fixtures/business-function.json` | BF-001 … BF-007 (7) | D1, ADR-0009, WBF-SPEC-0006 |
| Authorization | `fixtures/authorization.json` | AUTH-001 … AUTH-004 (4) | D6, ADR-0010 |
| Lifecycle | `fixtures/lifecycle.json` | LC-001 … LC-003 (3) | D12 |
| **Total** | | **33** | |

Also part of the release: `suite.json` (manifest) and `fixture.schema.json`.

### Changes since the Phase 0 draft (28 fixtures, unreleased)

- Added WF-008 negative sequence → `definition_rejected`.
- Added WF-009 non-integer sequence → `definition_rejected`.
- Added WF-010 sequence `0` is valid and runs first.
- Added BF-006 missing business resource → `not_found`.
- Added BF-007 business-rule violation raised by business logic → `business_rule_failure`.
- Changed WF-004 duplicate sequence: now `definition_rejected` with no step executed (D8 rejects at construction).
- Added `suite.json` and `fixture.schema.json`. Adapters now verify suite integrity and support `WBF_CONFORMANCE_REQUIRED=1`.
- Business Function statuses are now the native D1 vocabulary. The adapters' status-normalization layers were removed.

### Results at baseline

| Runtime | Branch (uncommitted) | Result | Known differences |
|---|---|---|---|
| Laravel (`business-framework-laravel`) | `phase0/m0-remediation` | 33/33 + integrity | none |
| Node (`business-framework-node`) | `phase0/m0-remediation` | 33/33 + integrity | none |

The normalized outcomes of the two runtimes are identical for all 33 fixtures.

### Scope limits

The suite covers narrow slices of five contract areas. It does not cover serialization, error codes and message hygiene, execution context, lifecycle ordering, the full validation vocabulary, modules or entities (CROSS_RUNTIME_CONFORMANCE.md §8). Passing it is not a general equivalence claim.

### Compatibility

Suite 0.1.0 requires runtimes that implement:

- D1: result statuses `success`, `validation_failure`, `authorization_failure`, `not_found`, `business_rule_failure`, `execution_failure`
- D8: required, integer, non-negative, unique step sequences, rejected at construction

Laravel tag `v0.1.0` and Node `0.4.0` as committed on `main` predate these changes and will **not** pass. Only the uncommitted Phase 0.1 branches do.
