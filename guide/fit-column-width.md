[All tools](README.md) · [Schedules](README.md#schedules) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FitColumnWidth.png) Set Width

Apply a paper width in millimetres to the same field in several schedules.

**GSI → Schedules → Presentation → Set Width**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use visible direct parameter columns in schedules without view templates or embedded tables.

## Steps

1. Choose the parameter and field type.
2. Enter a positive width in millimetres using a decimal point or comma.
3. Compare old and new widths and apply only the selected rows.

## Example

| Input | Action | Width | Section |
| --- | --- | --- | --- |
| 32.5 | Set Width | 32.5 mm | Schedules |

## Check your result

The chosen columns use the new width regardless of the project display units.

## What to watch for

Check the schedule on its sheet for text wrapping. Widths that look identical at 0.001 mm precision are skipped.

---

[← All tools](README.md) · [Align Columns →](align-columns.md)
