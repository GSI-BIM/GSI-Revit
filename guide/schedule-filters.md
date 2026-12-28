[All tools](README.md) · [Schedules](README.md#schedules) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ScheduleFilters.png) Filter Criteria

Trace the conditions that keep elements out of a schedule.

**GSI → Schedules → Rules → Filter Criteria**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project and identify a schedule with unexpected rows.

## Steps

1. Run Filter Criteria.
2. Find the schedule and review each rule, field and operand in order.
3. Select one row and click Show to inspect the schedule.

## Example

| Filter | Action | Condition | Section |
| --- | --- | --- | --- |
| Level | Filter Criteria | Equal | Schedules |

## Check your result

Each filtered primary definition lists its conditions, including tests on hidden fields and Filter by Sheet where supported (Revit 2023 and later).

## What to watch for

Decimal measurements are in Revit internal units. Element references use IDs. Check phase and other visibility settings separately.

---

[← All tools](README.md) · [Sorting Rules →](schedule-order.md)
