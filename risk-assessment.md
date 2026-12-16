# Can a passing result be trusted?

**Independent assessment · December 12, 2026 · [Gemara risk catalog](risk-catalog.yaml)**

Three reported issues share a failure mode. A tool reports success even though a downstream decision may be wrong. This assessment asks what a user could reasonably infer from each result and how to test a proposed fix.

The scope covers evaluation logs, schema compatibility checks and MCP migration. The reports establish reproducible behavior. They do not establish how often it happens in production or whether a release was affected.

## Priorities

| Rank | Risk | Severity | When the risk matters |
| --- | --- | --- | --- |
| 1 | R01 · Misleading evaluation summary | High | A gate relies on the top-level result alone. |
| 2 | R02 · Missed compatibility break | High | A new breaking change matches an old exception. |
| 3 | R03 · Version downgrade | Medium | A user saves or forwards the migration output. |

The catalog assumes low tolerance for incorrect automated decisions and version mismatches. These are proposed ratings for this exercise. Gemara maintainers have not approved them.

I ranked R01 first because a single inconsistent log could change an approval decision. R02 could affect many consumers, but requires a matching schema change to reach release. R03 can be reproduced on both example catalogs. Its medium rating assumes the original file is retained. Overwriting the only copy would warrant reassessment.

## R01 · Verify the summary before approving a run

**Evidence.** [Gemara #693](https://github.com/gemaraproj/gemara/issues/693) describes a log that passes schema validation with a failed assessment under a passing summary. A schema check alone cannot establish that the summary agrees with the underlying results.

**Proposed check.** Recompute each control result from its assessments, then the overall result from the controls, using the SDK’s aggregation rules. Flag disagreements before the gate makes a decision.

**Regression test.** Start with a consistent passing log. Change one assessment to `Failed` and leave its parents unchanged. The gate should flag the inconsistency. After both parents are corrected to `Failed`, the log should be consistent and the gate should still withhold approval.

## R02 · Check exceptions against each new baseline

**Evidence.** [Gemara #703](https://github.com/gemaraproj/gemara/issues/703) reports that removing the required `objective` field from `#Control` passed the compatibility check with the exception file enabled. The same comparison reported four errors without it.

**Proposed check.** Review exceptions on every baseline update and remove entries that no longer match. [PR #731](https://github.com/gemaraproj/gemara/pull/731) merged on December 12 and removed 70 stale exceptions. Five RACI exceptions remain for the v1.6.0 baseline.

**Regression test.** Compare an unchanged compatible schema and a copy missing `Control.objective` against the same v1.6.0 baseline with the revised exceptions enabled. The first check should pass and the second should fail specifically on the removal.

## R03 · Compare versions before rewriting a catalog

**Evidence.** [Gemara MCP #164](https://github.com/gemaraproj/gemara-mcp/issues/164) describes a migration that compares version strings for equality. At [MCP revision a1d494a](https://github.com/gemaraproj/gemara-mcp/blob/a1d494a/internal/server/migrate.go#L113), both [the web service catalog](my-catalog.yaml) and [the container catalog](control-catalog.yaml) produced output labeled `v1.5.0` from inputs labeled `1.6.0`.

**Proposed check.** Normalize the optional `v` prefix and compare semantic versions before transforming the artifact. Preserve the input when its version is equal to or newer than the target.

**Regression test.** With target `v1.5.0`, supply `1.5.0`, `v1.5.0` and `1.6.0`. None should produce a rewritten artifact. A supported older fixture should still migrate and validate against the target schema.

## Validate the catalog

Run from the repository root with CUE installed.

```bash
cue vet -c -d '#RiskCatalog' github.com/gemaraproj/gemara@v1.6.0 risk-catalog.yaml
```

A successful check exits silently. It verifies the catalog structure. The proposed regression tests above require separate checks in the relevant projects.
