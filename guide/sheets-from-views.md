[All tools](README.md) · [Sheets](README.md#sheets) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SheetsFromViews.png) Sheets from Views

Place one unplaced drawing on each new sheet, ordered by view name.

**GSI → Sheets → Production → Sheets from Views**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Load a title block and check view scales. The command keeps the current scales.

## Steps

1. Choose the title block and select unplaced views.
2. Enter the first sheet number with a numeric ending.
3. Check each view and number. Deselect conflicts before applying.

## Example

| Views selected | Action | Sheets created | Section |
| --- | --- | --- | --- |
| 3 floor plans | Sheets from Views | 3 | Sheets |

## Check your result

Each new sheet takes its view name and has one viewport at the sheet centre.

## What to watch for

Review margins and labels manually. The sheet centre can differ from the centre of the usable drawing area.

---

[← All tools](README.md) · [Convert Placeholders →](build-placeholders.md)
