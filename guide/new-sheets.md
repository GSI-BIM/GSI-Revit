[All tools](README.md) · [Sheets](README.md#sheets) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/NewSheets.png) Create Sheets

Create a sequence of blank sheets with one title block type and a shared name.

**GSI → Sheets → Production → Create Sheets**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Load a title block and check the numbering range, including placeholders.

## Steps

1. Choose a title block and enter the number of sheets.
2. Enter the common sheet name and first number, such as M-101.
3. Deselect occupied numbers and apply the remaining rows.

## Example

| Start at | Action | Three sheets | Section |
| --- | --- | --- | --- |
| M-009 | Create Sheets | M-009 to M-011 | Sheets |

## Check your result

The new sheets appear in the Project Browser. Numbers keep their leading zeros.

## What to watch for

A selected number already in use stops creation. Deselect that row or use a different starting number. Skipped rows leave gaps.

---

[← All tools](README.md) · [Sheets from Views →](sheets-from-views.md)
