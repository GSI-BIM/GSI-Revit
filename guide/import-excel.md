[All tools](README.md) · [Data](README.md#data) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.8/Guide.html)

# ![](icons/ExcelImport.png) Import Excel

Copy a worksheet or range into an editable Revit schedule header.

**GSI → Data → Schedules → Import Excel**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/import-excel.mp4) · Recorded with an earlier English interface.

## Before you start

Save your workbook as XLSX. GSI copies the displayed content as static text. Edits to the workbook will not update a previous import.

## Steps

1. Click **Select Excel…** and choose the workbook. Select the worksheet you want. Keep the workbook saved so GSI reads the latest version on disk.
2. Enter **A1:C5** in **Range** and click **Refresh Preview**. Leave the range empty to use the sheet’s populated area. Review cell boundaries, merged cells and warnings.
3. Enter a new schedule name and click **Create Schedule**. Open the created schedule and inspect the header text.

## Example

| Workbook | Range | Preview | Output |
| --- | --- | --- | --- |
| Notes.xlsx | A1:C5 | 5 rows × 3 cols | Static header |

## Check your result

For a filled A1:C5 range, compare five rows and three columns.

## What to watch for

If values are stale, recalculate and save the workbook before importing again. Use a distinct schedule name for the new snapshot.

---

[← All tools](README.md) · [Plans by Scope →](plans-by-scope.md)
