[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FootingLevels.png) Foundation Depths

Read bottom and top Z coordinates and vertical extents of foundation bounds.

**GSI → Structure → Foundations → Foundation Depths**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select foundation instances or clear the selection to read all host foundations.

## Steps

1. Compare internal Z coordinates in metres.
2. Check the height of each model bounding box in millimetres.
3. Show an instance or save the visible table.

## Example

| Bottom | Action | Top | Section |
| --- | --- | --- | --- |
| −2.5 m | Foundation Depths | −1.8 m | Structure |

## Check your result

Each foundation with bounds has a bottom, a top and an overall height.

## What to watch for

These values use internal model coordinates. Bounding boxes can include family controls and do not identify a specific face or level offset.

---

[← All tools](README.md) · [Foundation Hosts →](footing-hosts.md)
