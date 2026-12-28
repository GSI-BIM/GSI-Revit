[All tools](README.md) · [View Control](README.md#view-control) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/OffSheetChildren.png) Missing Sheet Parts

Identify dependent views left out of a partially placed group.

**GSI → View Control → View sets → Missing Sheet Parts**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use dependent model views with at least one sibling placed on a sheet.

## Steps

1. Run Missing Sheet Parts.
2. Check the primary name and the number of placed children.
3. Open an unplaced child to decide if it belongs on a sheet.

## Example

| Children | Action | Placed | Section |
| --- | --- | --- | --- |
| 4 | Missing Sheet Parts | 3 | View Control |

## Check your result

Each row is an unplaced dependent with at least one placed sibling.

## What to watch for

A group with no placed children is excluded even if its primary is on a sheet.

---

[← All tools](README.md) · [Section Box Sizes →](section-boxes.md)
