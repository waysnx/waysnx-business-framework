---
documentId: WBF-ARCH-CONF-0001
title: Cross-Runtime Conformance Testing Strategy
status: Suite 0.2.0 canonical 36-fixture baseline approved (WBF-12G); ADR-0008 Accepted 2026-11-01
version: 0.3.0
date: 2026-11-01
---

# Cross-Runtime Conformance Testing Strategy

## 1. Goal

One set of technology-independent fixtures, owned by Core, is executed by every runtime with its **native** test framework: PHPUnit for Laravel and Jest for Node. Every runtime gets the same inputs and the same expected **business outcomes**. The goal is equivalent business behavior, not identical internals.

A runtime may claim conformance or parity only as described in REPOSITORY_OWNERSHIP §7.

## 2. Location and layout

```text
waysnx-business-framework/tests/conformance/
├── README.md
├── RELEASE_NOTES.md         suite release notes (0.1.0 historical baseline; 0.2.0 canonical)
├── suite.json               manifest: version, contracts, fixture IDs, fixtureCount
├── fixture.schema.json      JSON Schema for fixture files
└── fixtures/
    ├── validation.json          VAL-001 … VAL-009
    ├── workflow.json            WF-001 … WF-010
    ├── business-function.json   BF-001 … BF-007
    ├── authorization.json       AUTH-001 … AUTH-004
    └── lifecycle.json           LC-001 … LC-003
```

`specification/conformance/` is reserved for normative conformance requirements (prose). Executable fixtures live under `tests/` (ADR-0008).

## 3. Fixture format and suite manifest

Each fixture file declares `contract`, `suiteVersion`, `inputFormat` and `expectedFormat`, plus a `fixtures` array. Each fixture contains:

| Field | Meaning |
|---|---|
| `id` | Fixture ID (`VAL-002`), pattern `^[A-Z]+-\d{3}$`, unique across the suite, never reused |
| `description` | Scenario |
| `input` | Technology-neutral input. It never names runtime classes. Behaviors are declarative (`succeed`, `fail`, `throw`, `rule_violation`, `rule_violation_in_logic`, `resource_missing`; `allow`, `deny`, `none`, `invalid`, `permission`). For `permission`, the function declares `permissions`, the caller holds `callerPermissions`, and the fixture authorizer allows only when every declared permission is held |
| `expected` | Expected **normalized** outcome. Non-empty. Only keys allowed for the contract (`suite.json` `expectedKeys`) |
| `metadata` | `decisions`, `findings` |

Assertions are partial: only the keys in `expected` are compared. Lists are compared in order. Objects are compared after key sorting.

`suite.json` is the source of truth for what the suite contains. Before any fixture result is trusted, each adapter runs a **suite integrity** test that checks:

- every contract file listed exists, declares the manifest `suiteVersion` and its `contract`
- the file contains exactly the manifest `fixtureIds`, in order, without duplicates
- every fixture has `id`, `description`, `input`, a non-empty `expected`
- `expected` uses only the contract's `expectedKeys`, and `expected.status` (where present) is one of the contract's `statuses`
- the total equals `fixtureCount` (36)

`fixture.schema.json` (JSON Schema draft 2020-12) documents the same rules for editors and external tools. The adapters implement the checks natively and do not add a schema-validation dependency.

## 4. Runtime adapters

| Runtime | Adapter | Known differences | Default fixture location | Environment |
|---|---|---|---|---|
| Laravel | `tests/Conformance/ConformanceTest.php` (PHPUnit data provider, testsuite `conformance`) | `tests/Conformance/conformance-known-differences.json` | `../waysnx-business-framework/tests/conformance/fixtures` | `WBF_CONFORMANCE_FIXTURES`, `WBF_CONFORMANCE_REPORT`, `WBF_CONFORMANCE_REQUIRED` |
| Node | `src/__tests__/conformance.test.ts` (Jest) | `src/__tests__/conformance-known-differences.json` | same | same |

Shared behavior:

| Situation | Local (default) | CI (`WBF_CONFORMANCE_REQUIRED=1`) |
|---|---|---|
| Fixtures or `suite.json` missing | Skipped, with a message naming the expected path | **Fails** with `CONFIGURATION ERROR: …` |
| Suite integrity problem | Fails | Fails |
| Unlisted fixture fails | Fails | Fails |
| Listed known difference fails | Reported (incomplete / `test.failing`) | Same |
| Listed known difference passes | **Fails** (the list must stay accurate) | Same |

With `WBF_CONFORMANCE_REPORT` set, each adapter writes `{runtime, suiteVersion, total, passed, failed, results[]}`. Each result includes the **normalized actual outcome**, so reports from two runtimes can be diffed directly.

Both known-differences files are currently empty (`{}`).

## 5. CI (prepared, not active)

Each runtime has `.github/workflows/conformance.yml`:

- checks out `waysnx/waysnx-business-framework` at ref **`conformance-v0.1.0`** (retired reference, see section 10.8)
- sets `WBF_CONFORMANCE_REQUIRED=1` and `WBF_CONFORMANCE_FIXTURES` to the checkout's `tests/conformance/fixtures`
- runs the native adapter and uploads the JSON report

The trigger is `workflow_dispatch` only. The Core fixtures and the tag `conformance-v0.2.0` now exist. **Activation** (approved under ADR-0008, not yet done) also requires pinning the checkout ref to the full Core SHA (section 10.4) and adding `push` and `pull_request` triggers. With the current `conformance-v0.1.0` ref, a manual run fails at checkout, because that tag does not exist. The existing `ci.yml` in each runtime is unchanged; there the conformance tests skip because no Core checkout is present.

## 6. Normalization rules (authoritative list)

Normalization exists so that runtimes can be compared by **business meaning** without identical representations. **Only the rules below are permitted.** Any normalization that would make a real behavioral difference disappear is forbidden (§6.6).

### 6.1 General

| Concern | Rule |
|---|---|
| Key casing | Fixtures use camelCase. Adapters build normalized outcomes directly in camelCase. No runtime output is re-cased |
| Identifiers | Generated IDs (`executionId`, issue UUIDs) are never compared |
| Dates and times | Timestamps and durations are never compared |
| Stack traces, internal metadata, messages | Never compared. Error **categories, codes and reasons** are compared instead |

### 6.2 Business Function result status (removed in Phase 0.1)

Phase 0 mapped Node `rule_failure`/`failure` and Laravel exceptions to the D1 vocabulary. Since D1 was implemented (WBF-SPEC-0006), both runtimes emit the D1 statuses natively:

- Node: `BusinessFunctionResult.status`, used as is.
- Laravel: `BusinessFunctionRuntime::run()` → `ExecutionResult::$status`, used as is.

No status mapping remains in either adapter.

### 6.3 Laravel exception mapping (removed in Phase 0.1)

Replaced by `run()` and the classification in WBF-SPEC-0006 §3, which lives in the runtime, not in the adapter. The former `unclassified_failure` value no longer occurs.

### 6.4 Workflow error kinds

Neither runtime emits workflow error codes for step failures yet. Error messages are mapped to kinds by these patterns only:

| Pattern | Kind |
|---|---|
| `No business function (runtime )?registered` | `function_not_registered` |
| `duplicate sequence` | `duplicate_sequence` |
| `duplicate step id` | `duplicate_step_id` |
| `Step '<id>' failed` | `step_failed` |
| anything else | `unclassified` (never matches an expectation) |

A definition the runtime refuses to construct is normalized to status `definition_rejected`. The adapters treat only the sequencing errors of WBF-SPEC-0007 (Laravel `WorkflowDefinitionException`; Node `WorkflowDefinitionError`) and duplicate-ID errors as rejection. Any other construction error propagates and fails the fixture.

### 6.5 Validation issues

Each issue is normalized to `{ruleId, field, code}` and grouped by severity into `errors` and `warnings`. Mapping:

- Laravel: `ruleId`, `target`, `errorCode`
- Node: `context.ruleId`, `context.field`, `code`

**Omitted field.** When a validation rule definition omits its `field` property, the conformance representation normalizes the missing field to `null`. Laravel represents an omitted field as an empty `target`, and Node as an absent or `undefined` `context.field`. Both normalize to `null`. The rule still fails with its code (`WBF.VALIDATION.INVALID_RULE` for a `required` rule without a field), so this is a representation rule and does not hide the failure. Fixture VAL-010 covers this case.

**Explicit null.** The current Core contract does not define an explicitly supplied `null` `field` separately from an omitted one. Suite 0.2.0 has no fixture for it. In the observed cases, both runtimes report `null`. That observation does not establish a specified equivalence.

**Explicit empty string.** The current Core contract does not define an explicitly supplied empty-string `field`. The omitted-field rule does not apply to it automatically. Suite 0.2.0 has no fixture for this case, so it is not a conformance requirement. Observed behaviour differs between runtimes:

- Laravel reports `null` for a `required` rule and for an unknown-type rule.
- Node reports `null` for a `required` rule, and `""` for an unknown-type or custom rule.

For a `required` rule, both runtimes fail with `WBF.VALIDATION.INVALID_RULE`. For an unknown-type rule, both fail with `WBF.VALIDATION.UNKNOWN_RULE`. For the observed rule types, the runtimes differ only in the reported `field` value. This difference is not a conformance failure, because the Core contract does not define this case. A future Core decision, with corresponding fixtures, is required before identical behaviour is mandated.

`status` is `passed` exactly when there is no error-severity issue.

### 6.6 Forbidden

- Mapping an exception or status to a category the runtime does not itself express.
- Ignoring keys listed in `expected`.
- Reordering `executionOrder`, `completedSteps`, `errors` or `warnings`.
- Treating `unclassified*` as a match.
- Editing a fixture to accommodate a runtime.

## 7. Conformance report (suite 0.1.0, 2026-11-01)

> Historical record of the 33-fixture baseline. For the current working-tree collection (36 fixtures) and the version proposal, see section 10.

Commands (run with `WBF_CONFORMANCE_REPORT` set):

- Laravel: `vendor/bin/phpunit --testsuite conformance`
- Node: `npx jest src/__tests__/conformance.test.ts`

| Contract | Fixtures | Laravel | Node |
|---|---|---|---|
| Validation | 9 | 9/9 | 9/9 |
| Workflow | 10 | 10/10 | 10/10 |
| Business Function | 7 | 7/7 | 7/7 |
| Authorization | 4 | 4/4 | 4/4 |
| Lifecycle | 3 | 3/3 | 3/3 |
| **Total** | **33** | **33/33** | **33/33** |

Plus one suite-integrity test per runtime (passes in both).

Cross-runtime diff of the normalized actual outcomes in the two reports: **33 identical, 0 different**.

Phase 0 differences now resolved:

| Fixture | Phase 0 (Laravel) | Now | Resolved by |
|---|---|---|---|
| WF-003 missing sequence | `completed`, order `B,A,C` | `definition_rejected` | D8, WBF-SPEC-0007 |
| BF-004 business rule failure | `unclassified_failure` | `business_rule_failure` | D1, `run()` + phase fallback |
| BF-005 execution failure | `unclassified_failure` | `execution_failure` | D1, `run()` |

Fixtures added in Phase 0.1: WF-008 (negative sequence), WF-009 (non-integer sequence), WF-010 (sequence zero valid), BF-006 (missing business resource → `not_found`), BF-007 (rule violation raised by business logic → `business_rule_failure`). WF-004 changed from a fail-at-execution expectation to `definition_rejected`, because D8 rejects duplicates at construction.

Negative controls, run against temporary copies of the fixtures. Each one failed in both runtimes, as required:

| Control | Detected by |
|---|---|
| Duplicate fixture ID | integrity |
| Empty `expected` | integrity |
| Status not allowed for the contract | integrity |
| Wrong expectation (WF-002 order `A,C,B`) | fixture comparison |
| `fixtureCount` mismatch | integrity |
| Core checkout missing with `WBF_CONFORMANCE_REQUIRED=1` | `CONFIGURATION ERROR` |

Without `WBF_CONFORMANCE_REQUIRED`, a missing checkout skips.

**Parity statement (historical, suite 0.1.0).** Both runtimes produced identical normalized outcomes for all 33 fixtures of suite 0.1.0. That covers narrow slices of five areas: `required`/unknown-rule validation, step sequencing and fail-fast, Business Function result statuses, fail-closed authorization and lifecycle enablement. It is **not** a general equivalence claim. Everything in §8 is unverified. For the current suite 0.2.0 (36 fixtures, tag `conformance-v0.2.0`), see section 10. Runtime CI integration for suite 0.2.0 is not yet active.

## 8. Not yet covered (planned)

| Area | Planned fixtures | Blocked by |
|---|---|---|
| Serialization | Canonical BFD round-trip, definition key casing | BFD schema (M2) |
| Errors | Public message hides internals (BF-ERR-03), error codes | M2 |
| Execution context | Correlation ID propagation (NOD-09), tenant propagation | Context contract (M2) |
| Lifecycle order | `afterStep` / `afterWorkflow` on failure (NOD-08) | Lifecycle event contract (M2) |
| Validation vocabulary | `type`, `minLength`/`maxLength`, `min`/`max`, `enum`, `pattern`, `compare` boundaries; `errors[]`/`warnings[]` on BF results | ADR-0007 vocabulary (M4) |
| Modules | Circular dependency rejection | Spec DR-03 enforcement decision |
| Entities | Identity, soft delete, revision conflict, audit from actor, undeclared attributes | ADR-0006 (M5, blocked) |

## 9. Rollout

| Step | Status |
|---|---|
| C0 fixture format + initial fixtures | **Done** (33 fixtures) |
| C1 adapters in both runtimes, known-difference lists | **Done** (lists empty) |
| C2 fix the P0/P1 runtime defects | **Done** for M0 scope and D1/D8 |
| C3 CI wiring against a pinned Core tag | **Prepared** (`conformance.yml`, manual trigger). Core baseline and tag `conformance-v0.2.0` are published (Core commit `68be96acd84150b26e7b29f39db928b7d80f9429`). Runtime pinning to that SHA and activation are not yet done. Separate CI integration task |
| C4 fixture schema, suite manifest | **Done**. Remaining areas (§8) open |

## 10. Versioning, release identity and immutable baseline (WBF-12G)

**Status: suite version 0.2.0 is published.** The Platform Owner approved suite version `0.2.0` for the canonical 36-fixture baseline. Canonical commit `68be96acd84150b26e7b29f39db928b7d80f9429` exists on the publication branch `wbf-12n-core-publication`. PR #3 proposes merging this commit into Core `main`. PR #3 is open and not merged. Tag `conformance-v0.2.0` already exists and points to that commit. This section records the conventions that apply. Runtime CI pinning and activation are separate activities and are not covered by this document's status.

### 10.1 Version concepts, kept separate

| Concept | Where it is recorded | Current value | Changes when |
|---|---|---|---|
| WBF Core preview identifier | Core README badge and status, tag `v1.0.0-preview` | `1.0.0-preview`. It identifies the Core repository preview. It is not a specification version and not a suite version | The Core repository release identity changes (decision N8) |
| WBF specification | `specification/` front matter | WBF-SPEC-0000 to 0007 are Draft | A normative specification changes |
| Conformance suite | `suite.json` `suiteVersion`, and `suiteVersion` in each fixture file | `0.2.0`, the canonical 36-fixture baseline. The committed `0.1.0` baseline had 33 fixtures and is historical | Fixtures or contract rules change |
| Laravel package | `composer.json` (no version field), Git tags, Packagist | Published `v0.1.0`. Planned corrective release `0.2.0`, not released | A Laravel package is released |
| Node.js package | `package.json` `version`, npm | Published `0.4.0`. Planned corrective release `0.5.0`, not released | A Node.js package is released |

Rules:
- The Core preview identifier is never used as a suite version.
- A suite version bump does not require a package version bump, and a package version bump does not require a suite version bump.
- Each package release states the conformance suite version and the full Core commit SHA it was verified against. Laravel `0.2.0` and suite `0.2.0` are separate numbers that happen to coincide.

### 10.2 Canonical baseline facts

| Item | Committed baseline (Core `HEAD` `4292d17`) | Canonical baseline (tag `conformance-v0.2.0`, commit `68be96a…`) |
|---|---|---|
| `suiteVersion` | `0.1.0` | `0.2.0` |
| `fixtureCount` | 33 | 36 |
| Fixtures added | none | AUTH-005, AUTH-006, VAL-010 |
| Existing expected outcomes changed | none | none |
| Adapters | Committed in both runtimes before WBF-12B. They cannot run the `permission` mode or the VAL-010 normalization | Adapter changes that support both are committed locally on runtime branches `wbf-12l-laravel-adapter` (`e05c5b7…`) and `wbf-12l-node-adapter` (`0e8bd1c…`). They are not yet pushed, and not merged into the runtime main branches |

### 10.3 Explicit empty-string field

A6.5 stands as clarified in WBF-12F. An omitted field normalizes to `null`. An explicitly supplied empty string is unspecified. No production runtime change is authorized for it, and no fixture in suite 0.2.0 covers it.

### 10.4 Tag and CI plan (status)

1. Commit the canonical baseline. **Done:** commit `68be96acd84150b26e7b29f39db928b7d80f9429`, parent `4292d179941938e21b1c539a8f37f9acabb1cc55`, on the publication branch `wbf-12n-core-publication`. PR #3 proposes merging it into Core `main`. PR #3 is open and not merged.
2. Create the annotated tag `conformance-v0.2.0` on that commit. **Done:** tag object `038d0f91b511767794f461cc01dbd429be1aeb57`, peeling to `68be96acd84150b26e7b29f39db928b7d80f9429`, published on `origin`.
3. Record the full commit SHA in the tag annotation and in the runtime CI pin. Do not write it into the digested suite files (`RELEASE_NOTES.md` and `README.md` included), because that would change their digests and the commit would no longer match. The tag annotation carries the SHA. The runtime pin is not yet done.
4. The obsolete reference `conformance-v0.1.0` is retired. No retroactive tag is created, and no existing tag is moved.
5. **Not done:** change both runtimes' `conformance.yml` to `ref: 68be96acd84150b26e7b29f39db928b7d80f9429 # conformance-v0.2.0`. This is a separate runtime CI integration task.

### 10.5 Immutable references

- A tag names a suite. A full 40-character commit SHA identifies its content. A tag can be moved or deleted, and a commit SHA cannot.
- Runtime CI checks out the full SHA and keeps the tag as a comment.
- Runtime reports (`WBF_CONFORMANCE_REPORT`) record `suiteVersion`. The Core SHA is recorded alongside each report.
- Integrity: SHA-256 digests of the suite files, computed over LF-normalized content, using the method documented in `docs/audit/RELEASE_READINESS_REVIEW.md`. The method was reproduced from committed blobs for suite 0.1.0. The digests for suite 0.2.0 are recorded with the tag, outside the files they cover.

### 10.6 Laravel and Node.js consumption

Both runtimes reference the same full Core commit SHA. Both run the same 36 fixtures and report the suite version they verified.

### 10.7 Future fixture changes

- Fixture IDs are never reused.
- Additive fixtures: MINOR suite bump, with a `RELEASE_NOTES.md` entry.
- Changed expected outcome or normalization rule: MINOR while in 0.x, with a breaking note and evidence from both runtimes.
- Wording or metadata only: PATCH.
- Every change updates `suite.json`, all fixture files and `RELEASE_NOTES.md`, and is tagged only after review.

### 10.8 CI reference status

The runtime `conformance.yml` files in the committed workflows still check out the retired reference `conformance-v0.1.0`, which does not exist. Core now publishes `conformance-v0.2.0` at `68be96acd84150b26e7b29f39db928b7d80f9429`, confirmed with `git ls-remote` after publication. The runtime workflows are not yet pinned to that SHA, and this document does not claim that they are. Pinning and activation are a separate CI integration task.
