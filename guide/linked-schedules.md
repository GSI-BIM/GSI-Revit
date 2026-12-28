[All tools](README.md) · [Schedules](README.md#schedules) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/LinkedSchedules.png) Link Inclusion

Check which eligible schedules are set to include elements from linked models.

**GSI → Schedules → Rules → Link Inclusion**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project containing the schedule definitions.

## Steps

1. Run Link Inclusion.
2. Search for Links included or Host only.
3. Select a schedule and click Show to inspect its contents.

## Example

| Schedule | Action | Scope | Section |
| --- | --- | --- | --- |
| Doors | Link Inclusion | Links included | Schedules |

## Check your result

The report distinguishes host-only schedules from those with linked elements enabled.

## What to watch for

Only primary definitions that support links are listed. Actual linked quantities still depend on loaded models and filters.

---

[← All tools](README.md) · [Merged Rows →](grouped-schedules.md)
