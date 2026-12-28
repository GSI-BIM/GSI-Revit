[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SpatialNumber.png) Number by Position

Number a selection in model coordinate order or by element ID.

**GSI → Data → Number and compare → Number by Position**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a writable text field. Check existing labels outside the selection.

## Steps

1. Pick the field and ordering axis.
2. Enter a prefix and a starting number such as 001.
3. Check the sequence before applying it.

## Example

| Start | Action | First label | Section |
| --- | --- | --- | --- |
| M- and 001 | Number by Position | M-001 | Data |

## Check your result

The first label combines the prefix and padded number.

## What to watch for

Curves use their midpoint. Excluding a preview row leaves a gap. Coordinates are model axes.

---

[← All tools](README.md) · [Compare Fields →](compare-fields.md)
