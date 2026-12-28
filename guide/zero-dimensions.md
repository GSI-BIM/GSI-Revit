[All tools](README.md) · [Documentation](README.md#documentation) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ZeroDimensions.png) Zero Segments

Flag linear dimensions with an effectively zero measured length.

**GSI → Documentation → Dimensions → Zero Segments**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a project with view-owned dimensions and available references.

## Steps

1. Run Zero Segments.
2. Check the owner view and listed segment numbers.
3. Compare each flagged span with its witness references.

## Example

| Segment | Action | Length | Section |
| --- | --- | --- | --- |
| 2 | Zero Segments | 0 mm | Documentation |

## Check your result

Single values use segment 1. Each chain lists only its zero segments.

## What to watch for

The test uses actual lengths within one billionth of a foot. A rounded zero may represent a nonzero measurement.

---

[← All tools](README.md) · [Chain Totals →](chain-totals.md)
