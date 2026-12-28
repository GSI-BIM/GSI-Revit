[All tools](README.md) · [Space](README.md#space) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/WallFinishAreas.png) Wall Finish Totals

Estimate gross room wall finish areas from perimeter and height.

**GSI → Space → Room finishes → Wall Finish Totals**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with enclosed rooms. Choose a phase when prompted.

## Steps

1. Run Wall Finish Totals.
2. Compare each room estimate with its finish group total.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Perimeter | Action | Height | Section |
| --- | --- | --- | --- |
| 16 m | Wall Finish Totals | 3 m | Space |

## Check your result

Each estimate multiplies room perimeter by nominal unbounded height.

## What to watch for

No door or window deductions. Check partial-height finishes and sloping surfaces separately.

---

[← All tools](README.md) · [Fill Base Finish →](fill-base-finish.md)
