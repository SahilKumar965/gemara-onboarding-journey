# Gemara onboarding friction log

I worked through the [first control catalog tutorial][tutorial] and the [Control Catalog Guide][guide] as a newcomer. I completed all four tutorial steps and built a second catalog from the guide’s Steps 1–3. Both files passed validation against Gemara v1.6.0.

**The biggest surprise was what a passing check meant.** CUE caught a misspelled group in my file, but it accepted a reference to a threat missing from the example threat catalog. I would have found it helpful to see those two cases side by side in the guide.

## Findings at a glance

I recorded **four medium** issues that slowed me down or left me unsure how to proceed and **three low** issues that made the instructions harder to follow. None blocked completion.

| ID | What I encountered | Impact | Follow-up |
| --- | --- | --- | --- |
| [F01](#f01) | My shell couldn’t find CUE after installation | Medium | Worked around locally |
| [F02](#f02) | The group error highlighted the valid ID first | Medium | Reproduced |
| [F03](#f03) | The guide pointed to an FAQ answer I couldn’t find | Medium | [Issue drafted](issue-draft-faq-note.md) |
| [F04](#f04) | The example threat catalog URL changed between steps | Low | Use one URL |
| [F05](#f05) | The guide repeated validation before and after assembly | Low | Combine the steps |
| [F06](#f06) | Three incorrect references passed validation | Medium | Reproduced |
| [F07](#f07) | I couldn’t tell whether to complete the threat guide first | Low | Clarify prerequisites |

## How to reproduce the checks

- **Original walkthrough, December 7, 2026** — Ubuntu, Go 1.26.8, CUE v0.15.1.
- **Repeat checks, December 12, 2026** — CUE v0.18.0, using the same Gemara v1.6.0 schema.
- **Documentation reviewed** — [website revision `fec8686`][snapshot]. Step numbers below refer to that revision.

Run these commands from the directory containing [my-catalog.yaml](my-catalog.yaml) and [control-catalog.yaml](control-catalog.yaml). Both commands succeeded with no output.

```bash
cue vet -c -d '#ControlCatalog' github.com/gemaraproj/gemara@v1.6.0 my-catalog.yaml
cue vet -c -d '#ControlCatalog' github.com/gemaraproj/gemara@v1.6.0 control-catalog.yaml
```

To repeat the experiments, change one value at a time in a copy of the indicated file. Run the same command with the copy’s filename and start each test from the original.

| File | Change | Result |
| --- | --- | --- |
| `my-catalog.yaml` | In the first control’s `group`, change `EXAMPLE.WEB.ACCESS` to `EXAMPLE.WEB.ACESS` | Rejected |
| `control-catalog.yaml` | Change threat ID `SEC.SLAM.CM.THR01` to `SEC.SLAM.CM.THR99` | Passed |
| `control-catalog.yaml` | Change imported control ID `CCC.Core.CN05` to `CCC.Core.NOPE` | Passed |
| `control-catalog.yaml` | Change a control’s `threats.reference-id` from `SEC.SLAM.CM.THR` to `SEC.SLAM.CM.TYPO`, leaving `metadata.mapping-references` unchanged | Passed |

## First control catalog tutorial

<a id="f01"></a>
### F01 · CUE was installed but unavailable in Bash

After running `go install cuelang.org/go/cmd/cue@v0.15.1`, I ran `cue vet` and got `Command 'cue' not found`. The tutorial’s PATH adjustment worked in the current shell. I added the same adjustment to `~/.bashrc` so it would persist in new Bash sessions.

**Suggested change** — Explain how long the PATH adjustment lasts and show how to verify the installation with `cue version` in a new terminal.

**Related work** — [Gemara issue #673](https://github.com/gemaraproj/gemara/issues/673) and [website PR #75](https://github.com/gemaraproj/website/pull/75).

<a id="f02"></a>
### F02 · The group error highlighted the valid ID first

In Step 3, I deliberately dropped a “C” from the first control’s group. The tutorial correctly predicted the error. I still had to work out which value to change.

```text
_groupValidation."0": invalid value ["EXAMPLE.WEB.ACCESS"] (does not satisfy list.Contains("EXAMPLE.WEB.ACESS")):
    ../../../.cache/cue/mod/extract/github.com/gemaraproj/gemara@v1.6.0/controlcatalog.cue:28:47
    ../../../.cache/cue/mod/extract/github.com/gemaraproj/gemara@v1.6.0/controlcatalog.cue:28:30
    ./my-catalog.yaml:27:12
```

The list after “invalid value” contains the **correct** ID. The typo appears inside `list.Contains(...)`. The last location points to the line I needed to edit. The first two point into the cached schema.

**Suggested change** — Lead the troubleshooting instructions with “Open the location in your YAML file and compare the value inside `list.Contains(...)` with the declared IDs.” The same validation pattern appears in `controlcatalog.cue`, `capabilitycatalog.cue` and `auditlog.cue`, so a clearer schema diagnostic could help across several document types.

## Control Catalog Guide

<a id="f03"></a>
### F03 · The FAQ reference had no clear destination

[Step 3][step3] includes this note.

> For how controls are automatically pulled into policy to mitigate high-severity risks, see the FAQ.

There was no link. The closest [FAQ entry][faq] I found, “Can I use different controls for different systems?”, discusses policy scope. It left me wondering whether I needed to import the controls myself.

I traced the note to [Gemara PR #318](https://github.com/gemaraproj/gemara/pull/318) in March 2026. It carried over into the [website reorganization](https://github.com/gemaraproj/website/pull/64).

**Suggested change** — Ask maintainers whether Gemara defines this behavior. If it does, link directly to the explanation. Otherwise, remove the note. I prepared an [issue draft](issue-draft-faq-note.md).

<a id="f04"></a>
### F04 · The threat catalog URL changed between examples

When I compared my assembled catalog with Step 5, I found one field with a different value.

| Location | Threat catalog URL |
| --- | --- |
| Step 1 | `file://threats.yaml` |
| Step 5 | `https://gemara.openssf.org/how-to/threat-assessment/threat-catalog.yaml` |

In the first form, `threats.yaml` occupies the host position in the URI, which makes it confusing as a local file example.

**Suggested change** — Use the published [example threat catalog][threats] in both steps. Show a local file separately if readers need that option.

<a id="f05"></a>
### F05 · Validation appeared twice

Step 4 asked me to validate the final catalog before Step 5 showed the assembled file. Step 5 then repeated the installation command, validation command and troubleshooting advice.

**Suggested change** — Combine Steps 4 and 5 under “Assemble and validate.” Show the full file first, then run validation once. [Website issue #79](https://github.com/gemaraproj/website/issues/79) covers the separate question of which CUE version to install.

<a id="f06"></a>
### F06 · Three incorrect references passed validation

Step 4 mentions “malformed `threats`” as an example of an error to fix. I wanted to know whether this included a correctly formatted ID that pointed nowhere.

The [repeat checks](#how-to-reproduce-the-checks) exposed two different gaps.

- **External entries.** The example threat catalog lists `THR01` through `THR05`. Changing the reference to `THR99` still passed. The altered imported control ID also passed. The command only received the control catalog. See [Gemara issue #584](https://github.com/gemaraproj/gemara/issues/584).
- **Local alias.** The undeclared alias `SEC.SLAM.CM.TYPO` passed even though the alias declarations were in the same file. See [Gemara issue #585](https://github.com/gemaraproj/gemara/issues/585) and [PR #596](https://github.com/gemaraproj/gemara/pull/596).

**Suggested wording for the guide**

> This command checks your control catalog against the Gemara v1.6.0 schema. It catches invalid local group references. Check each threat alias against `metadata.mapping-references` and confirm that each referenced entry exists in its source catalog.

<a id="f07"></a>
### F07 · I couldn’t tell whether to start with the threat guide

The introduction builds on the Threat Assessment Guide, “Optional Workflow” suggests I can skip it, and Step 0 assumes a threat catalog already exists. I paused to work out whether I had to write one before continuing.

**Suggested change** — Give readers a choice at the start. They can follow the walkthrough with the [example threat catalog][threats] or complete the [Threat Assessment Guide](https://gemara.openssf.org/how-to/threat-assessment/) for their own system.

## Related contributions

These investigations are separate from the seven walkthrough findings. In particular, the merged duplicate-ID fix addresses a different error from the group typo in F02.

| Investigation | Follow-up as of December 16, 2026 |
| --- | --- |
| [#678 · Duplicate-ID errors were hard to interpret](https://github.com/gemaraproj/gemara/issues/678) | [PR #700](https://github.com/gemaraproj/gemara/pull/700) merged. The error now names list positions. |
| [#693 · An evaluation log could report Passed despite a failed assessment](https://github.com/gemaraproj/gemara/issues/693) | Following Jenn’s feedback, I [updated the documentation on my branch](https://github.com/SahilKumar965/gemara/commit/de82671c3863593b60fee1ae353d8c6160f02161) to explain why readers should check individual results. |
| [#703 · Stale exceptions hid a breaking schema change](https://github.com/gemaraproj/gemara/issues/703) | [PR #731](https://github.com/gemaraproj/gemara/pull/731) merged and removed 70 stale exceptions. My follow-up [PR #743](https://github.com/gemaraproj/gemara/pull/743) proposes failing the check when an exception goes unused. It is open for review. |
| [Website #97 · Risk Catalog Guide overstates threat alias validation](https://github.com/gemaraproj/website/issues/97) | I reproduced the discrepancy with an undeclared threat alias and reported it to the website maintainers. |
| [gemara-mcp #164 · Migration downgraded the declared schema version](https://github.com/gemaraproj/gemara-mcp/issues/164) | I reported that migration changed the declared version from `1.6.0` to `v1.5.0` in both example catalogs. |

[tutorial]: https://github.com/gemaraproj/website/blob/fec86863629686712e466258fff3668480645eda/tutorials/first-control-catalog/index.md
[guide]: https://github.com/gemaraproj/website/blob/fec86863629686712e466258fff3668480645eda/how-to/control-catalog/index.md
[snapshot]: https://github.com/gemaraproj/website/tree/fec86863629686712e466258fff3668480645eda
[step3]: https://github.com/gemaraproj/website/blob/fec86863629686712e466258fff3668480645eda/how-to/control-catalog/index.md#L118
[faq]: https://github.com/gemaraproj/website/blob/fec86863629686712e466258fff3668480645eda/faq/index.md#L136
[threats]: https://gemara.openssf.org/how-to/threat-assessment/threat-catalog.yaml
