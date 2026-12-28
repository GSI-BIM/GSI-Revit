[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FootingOverlap.png) Overlapping Bounds

Find foundation pairs with a positive intersection of their model bounding boxes.

**GSI → Structure → Foundations → Overlapping Bounds**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select foundations to compare only against each other, or clear the selection to scan all host foundations.

## Steps

1. Review pair counts and missing bounds.
2. Find related IDs in each foundation row.
3. Show the pair and inspect the actual solids.

## Example

| Bounds | Action | Pairs | Section |
| --- | --- | --- | --- |
| 2 boxes | Overlapping Bounds | 1 | Structure |

## Check your result

Each candidate foundation lists IDs of the other overlapping bounds.

## What to watch for

Touching boundaries are excluded. This is a broad geometric screen, not a solid clash test. Check phases and design options. Limit the selection above 100,000 pairs.

---

[← All tools](README.md) · [Foundation Materials →](footing-materials.md)
