[All tools](README.md) · [Sheets](README.md#sheets) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/WherePlaced.png) Where Placed

Find which sheets contain a view, legend or schedule. Spot unplaced views and open a matching sheet.

**GSI → Sheets → Placement → Where Placed**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. Select one view in the Project Browser or a viewport or schedule on a sheet for a direct lookup.

## Steps

1. Run Where Placed. Without a single selection, search by view name, type or Unplaced.
2. Choose a view and click Open list. A single selection goes straight to the results.
3. Select one sheet and click Show to open it. Save CSV exports the visible rows.

## Example

| Segments | Action | Sheets | Section |
| --- | --- | --- | --- |
| 3 | Where Placed | 2 | Sheets |

## Check your result

Two segments on M-101 and one on M-102 give two sheet rows.

## What to watch for

The search excludes linked documents, placeholders and title block revision schedules. For schedules filtered by sheet, check the placed instance as well.

---

[← All tools](README.md) · [Change Title Blocks →](swap-title-blocks.md)
