# My Gemara onboarding journey

I worked through two [Gemara](https://gemara.openssf.org/) guides to learn how to write and validate security control catalogs. Along the way, I recorded seven places where I had to stop, reread the instructions or test an assumption.

**[Read the friction log](friction-log.md)** for the findings, reproduction steps and suggested improvements.

## What does a passing check tell me?

I changed one letter in a control’s group ID. CUE rejected the file. Then I changed a threat reference to an ID missing from the example threat catalog. The check passed.

That distinction matters when reviewing a catalog. A successful check against Gemara v1.6.0 still leaves me with a question to verify separately — does the referenced threat exist in the source catalog?

## Run the examples

With CUE installed, run these commands from the repository root. I used CUE v0.18.0 for the repeat checks. The first run may need network access to download the schema.

```bash
cue vet -c -d '#ControlCatalog' github.com/gemaraproj/gemara@v1.6.0 my-catalog.yaml
cue vet -c -d '#ControlCatalog' github.com/gemaraproj/gemara@v1.6.0 control-catalog.yaml
```

Both commands should finish silently. To try the [four changes I tested](friction-log.md#how-to-reproduce-the-checks), work on copies of the files.

| File | Where it came from |
| --- | --- |
| [my-catalog.yaml](my-catalog.yaml) | Two web service controls from the [first catalog tutorial](https://gemara.openssf.org/tutorials/first-control-catalog/) |
| [control-catalog.yaml](control-catalog.yaml) | Container management controls assembled from Steps 1–3 of the [Control Catalog Guide](https://gemara.openssf.org/how-to/control-catalog/) |

## From onboarding to dogfooding

The missing threat made me wonder what else a passing check could miss. I wrote a [risk assessment](risk-assessment.md) covering three cases where someone might rely on a misleading result. The [risk catalog](risk-catalog.yaml) records the severity and impact of each case. To validate it, run

```bash
cue vet -c -d '#RiskCatalog' github.com/gemaraproj/gemara@v1.6.0 risk-catalog.yaml
```

I explored the second risk, missed breaking changes, in my [Gemara dogfooding project](https://github.com/SahilKumar965/gemara-dogfooding). I modeled two controls and a policy, then ran six scenarios. In one test, deleting a required field made the compatibility check pass because four unused exceptions now matched the deletion. The [audit report](https://github.com/SahilKumar965/gemara-dogfooding/blob/main/reports/audit-report.md) shows why my local policy still held the simulated release for review.

## From observations to contributions

- **Documentation** — I turned a confusing FAQ reference into an [issue draft](issue-draft-faq-note.md) with reproduction steps and a question for maintainers.
- **Schema diagnostics** — I reported [confusing duplicate-ID errors](https://github.com/gemaraproj/gemara/issues/678). My [merged fix](https://github.com/gemaraproj/gemara/pull/700) identifies the list positions involved.
- **Compatibility checks** — I investigated [why a breaking schema change passed CI](https://github.com/gemaraproj/gemara/issues/703) and [removed 70 stale exceptions](https://github.com/gemaraproj/gemara/pull/731) in a merged fix.
- **Risk catalog validation** — I [reported a gap in the guide](https://github.com/gemaraproj/website/issues/97) after an undeclared threat alias passed validation.

The [contribution log](friction-log.md#related-contributions) also covers evaluation results and artifact migration.
