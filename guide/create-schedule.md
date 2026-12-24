[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/SpecificationTemplate.png) Create Schedule

Create a nine-column GSI schedule grouped by system and ordered by the sort key.

**GSI → Mode → Plumbing / Fire   /   Schedules → Create Schedule**

**GSI → Mode → Schedules + QA   /   Schedules → Create Schedule**

[Download the 0:21 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/create-schedule.mp4) · English on-screen instructions, no audio.

## Before you start

Fill GSI_Description first. Run System Name, Sort Order and Quantity in the appropriate discipline. Empty descriptions are filtered out.

## Steps

1. Click **Create Schedule** and check the template fields. Use **Plumbing / Fire** for the plumbing workflow or **Schedules + QA** for the general preset. Use **Refresh Fields** if prompted.
2. Enter a unique schedule name, such as **MEP Takeoff**. Review the selected fields. The template uses GSI_SystemName and GSI_SortOrder for grouping and sorting. Check any missing parameter bindings before proceeding.
3. Click **Create Schedule** in the window. Wait for the new schedule to open and inspect an example system group. In mixed models, add any further discipline filters in Revit.

## Example

| Required | Schedule | Group by | Visible columns |
| --- | --- | --- | --- |
| Description | MEP Takeoff | System name | 9 |

## Check your result

Check for nine visible columns and a known item with a description.

## What to watch for

If the schedule opens empty, inspect GSI_Description on a sample instance. For a field conflict, check the shipped parameter definition and instance binding before changing existing data.

---

[← Lesson index](README.md) · [Schedule Builder →](schedule-builder.md)
