[All tools](README.md) · [Views](README.md#views) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FocusIn3D.png) Focus in 3D

Create a new isometric view with a section box around selected model elements.

**GSI → Views → Coordination → Focus in 3D**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select model elements before running the command. The original view will stay intact.

## Steps

1. Enter the clearance in millimetres.
2. Check how many selected items have usable extents.
3. Confirm the new view name and inspect the section box.

## Example

| Clearance | Action | Extra width | Section |
| --- | --- | --- | --- |
| 500 mm | Focus in 3D | 1000 mm | Views |

## Check your result

The view contains the selection bounds plus the specified margin on all sides.

## What to watch for

Section boxes also show nearby geometry. A link instance includes the extents of the entire linked model.

---

[← All tools](README.md) · [Unplaced Views →](unplaced-views.md)
