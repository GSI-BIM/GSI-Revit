[All tools](README.md) · [Schedules](README.md#schedules) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ScheduleBounds.png) Table Bounds

Find schedule boxes extending past a title block before printing.

**GSI → Schedules → Presentation → Table Bounds**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use real sheets containing standard schedules.

## Steps

1. Run Table Bounds.
2. Review the table names and placement IDs on each flagged sheet.
3. Open the sheet and check margins or missing title blocks.

## Example

| Overrun | Action | Result | Section |
| --- | --- | --- | --- |
| 8 mm | Table Bounds | Outside title block | Schedules |

## Check your result

Offsets beyond 1 mm and unavailable boundaries are reported.

## What to watch for

Revit boxes can include margins. Title block geometry can differ from printable paper limits.

---

[← All tools](README.md) · [Table Overlaps →](schedule-clashes.md)
