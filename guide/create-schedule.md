[All tools](README.md) · [Data](README.md#data) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/SpecificationTemplate.png) Create Schedule

Create a nine-column GSI schedule grouped by system and ordered by the sort key.

**GSI → MEP → Plumbing / Fire → Create Schedule**

**GSI → Data → Schedules → Create Schedule**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/create-schedule.mp4) · Recorded with an earlier English interface.

## Before you start

Fill GSI_Description first. In **GSI → MEP**, on the appropriate panel, run **System Name**, **Sort Order** and a **Quantity** calculation. Empty descriptions are filtered out.

## Steps

1. Click **Create Schedule** and check the template fields. Use **GSI → MEP → Plumbing / Fire** for the plumbing workflow or **GSI → Data → Schedules** for the general preset. Use **Refresh Fields** if prompted.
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

[← All tools](README.md) · [Write Element IDs →](write-element-ids.md)
