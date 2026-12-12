# Control Catalog Guide points to a missing FAQ answer about automatic control imports

**Draft — awaiting submission** · [gemaraproj/website](https://github.com/gemaraproj/website/issues) · [Finding F03](friction-log.md#f03)

## What confused me

While following the Control Catalog Guide, I reached Step 3 and read this note.

> **Note:** For how controls are automatically pulled into policy to mitigate high-severity risks, see the FAQ.

I was deciding which controls to import. The note left me unsure whether marking a risk as high severity would select controls for me or whether I needed to list them in the policy myself.

## Steps to reproduce

1. Open the [Control Catalog Guide](https://gemara.openssf.org/how-to/control-catalog/) and go to “Step 3: Import or Define Controls.”
2. Look for a link in the note immediately below the heading.
3. Open the [FAQ](https://gemara.openssf.org/faq/) and search for “severity” and “automatically.”

**Expected** — A direct link explains whether risk severity triggers control imports and what the policy author needs to do.

**Observed** — The note has no link. The closest FAQ entry I found, “Can I use different controls for different systems?”, explains policy scope. It leaves the question about automatic imports unanswered.

## What I checked

- The website revision I reviewed contains the [original note][note] and the [FAQ entry about scope][scope].
- The policy guide explains [how to list catalog imports][imports] and [how risk appetite informs a mitigation decision][risk]. I couldn’t find a rule there that automatically selects controls based on severity.
- I traced the note to [Gemara PR #318](https://github.com/gemaraproj/gemara/pull/318) in March 2026. It carried over during the [website reorganization](https://github.com/gemaraproj/website/pull/64).

## Proposed resolution

Does Gemara define automatic control imports based on risk severity?

If so, I’d link the note directly to that explanation or add a short FAQ entry if the behavior is undocumented. Otherwise, I’d remove the note. I’m happy to send a PR once the intended behavior is clear.

[note]: https://github.com/gemaraproj/website/blob/fec86863629686712e466258fff3668480645eda/how-to/control-catalog/index.md#L118
[scope]: https://github.com/gemaraproj/website/blob/fec86863629686712e466258fff3668480645eda/faq/index.md#L136
[imports]: https://github.com/gemaraproj/website/blob/fec86863629686712e466258fff3668480645eda/how-to/policy/index.md#L114-L120
[risk]: https://github.com/gemaraproj/website/blob/fec86863629686712e466258fff3668480645eda/how-to/policy/index.md#L176
