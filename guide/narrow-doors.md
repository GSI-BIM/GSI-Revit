[All tools](README.md) · [Envelope](README.md#envelope) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/NarrowDoors.png) Narrow Doors

Find doors below a user-defined nominal width.

**GSI → Envelope → Doors and windows → Narrow Doors**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The report checks all relevant instances across phases, regardless of selection.

## Steps

1. Run Narrow Doors.
2. Enter a positive nominal width in millimetres.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Limit | Action | Width | Section |
| --- | --- | --- | --- |
| 900 mm | Narrow Doors | 800 mm | Envelope |

## Check your result

Each smaller nominal width is listed. Unavailable widths are flagged separately.

## What to watch for

Family width is not the clear passage width.

---

[← All tools](README.md) · [Floor Layers →](floor-layers.md)
