[All tools](README.md) · [Schedules](README.md#schedules) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/CompareSchedules.png) Compare Schedules

Compare two schedules by field order, filters, sorting and display settings.

**GSI → Schedules → Rules → Compare Schedules**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Choose two schedules in the same project. Prepare the intended standard as the reference.

## Steps

1. Select a reference schedule.
2. Choose a different schedule to compare with it.
3. Compare the same numbered entries in the two result rows or save CSV.

## Example

| Reference | Action | Compare | Section |
| --- | --- | --- | --- |
| Door A | Compare Schedules | Door B | Schedules |

## Check your result

The report shows differing settings for both sides, including missing fields and rules.

## What to watch for

The comparison covers primary definitions. It omits formula expressions, row data and styles. It includes Filter by Sheet from Revit 2023. Widths are rounded to 0.001 mm.

---

[← All tools](README.md) · [Align Tables →](line-up-schedules.md)
