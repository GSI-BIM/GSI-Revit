[All tools](README.md) · [View Control](README.md#view-control) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/MatchRange.png) Match Range

Transfer the relative view range to other floor plans.

**GSI → View Control → View templates → Match Range**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a plan with relative references or its own associated level.

## Steps

1. Choose the source plan.
2. Read top, cut, bottom and depth in order.
3. Check each proposed range and apply selected rows.

## Example

| Cut | Action | Bottom | Section |
| --- | --- | --- | --- |
| 1200 mm | Match Range | 0 mm | View Control |

## Check your result

Each target interprets the offsets relative to its own levels.

## What to watch for

Invalid target ranges and plans with templates or dependents are excluded. Plan regions are unchanged.

---

[← All tools](README.md) · [Template Controls →](template-controls.md)
