[All tools](README.md) · [Documentation](README.md#documentation) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ChainTotals.png) Chain Totals

Add the measured spans of each multi-segment linear dimension.

**GSI → Documentation → Dimensions → Chain Totals**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a project with view-owned dimensions and available references.

## Steps

1. Run Chain Totals.
2. Check the number of measured segments.
3. Compare the sum with the overall dimension.

## Example

| Spans | Action | Sum | Section |
| --- | --- | --- | --- |
| 3 | Chain Totals | 7200 mm | Documentation |

## Check your result

Each complete chain returns a sum in millimetres.

## What to watch for

The sum uses original values, including segments with text overrides. Incomplete chains are excluded.

---

[← All tools](README.md) · [Above and Below →](dimension-extras.md)
