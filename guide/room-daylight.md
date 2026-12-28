[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoomDaylight.png) Window to Floor Ratio

Estimate nominal window opening area relative to room floor area.

**GSI → Space → Room access → Window to Floor Ratio**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with enclosed rooms. Choose a phase when prompted.

## Steps

1. Run Window to Floor Ratio.
2. Check rooms marked incomplete before comparing percentages.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Openings | Action | Floor | Section |
| --- | --- | --- | --- |
| 3 m² | Window to Floor Ratio | 20 m² | Space |

## Check your result

Each valid ratio uses the sum of nominal window rectangles divided by room area.

## What to watch for

This excludes frame deductions and actual light transmission. It is not a daylight calculation.

---

[← All tools](README.md) · [Finish Conflicts →](finish-conflicts.md)
