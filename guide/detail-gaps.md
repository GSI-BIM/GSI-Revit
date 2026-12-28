[All tools](README.md) · [Issue](README.md#issue) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DetailGaps.png) Number Gaps

List missing positive detail numbers in the viewport sequence on each sheet.

**GSI → Issue → Drawing titles → Number Gaps**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use this check where numbering is expected to start at one.

## Steps

1. Run Number Gaps.
2. Read the missing numbers and ranges on each sheet.
3. Open a sheet with Show to inspect the numbering.

## Example

| Numbers | Action | Missing | Section |
| --- | --- | --- | --- |
| 1, 2, 5 | Number Gaps | 3–4 | Issue |

## Check your result

A sequence of 1, 2 and 5 reports a gap from 3 to 4.

## What to watch for

The check ends at the largest positive whole number. Letters and zero are ignored. Intentional gaps may remain.

---

[← All tools](README.md) · [Paper Sizes →](title-block-sizes.md)
