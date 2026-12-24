[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/GsiAudit.png) Check GSI Fields

Check selected GSI fields on mechanical and plumbing elements.

**GSI → Mode → Schedules + QA   /   Review → Check GSI Fields**

[Download the 0:20 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/check-gsi-fields.mp4) · English on-screen instructions, no audio.

## Before you start

Pick a few elements or plan to scan the entire loaded host model. This check leaves parameter values unchanged.

## Steps

1. Choose the scope and tick the fields to check. The available checks cover GSI_SystemName, GSI_Description, GSI_Quantity, GSI_Unit and GSI_ElementId.
2. Click **Check**, then filter the remarks. Search for the parameter, category or ID. Try GSI_Description if an item is missing from a preset schedule.
3. Select a row and choose **Show** or **Copy ID**. Correct the source with the appropriate command, such as **Populate Schedule Fields**, and repeat the same check.

## Example

| Check | Finding | Correct | Recheck |
| --- | --- | --- | --- |
| GSI_Description | Empty field | Supply fan | No remark |

## Check your result

A corrected description should disappear from the remarks.

## What to watch for

If issues persist, check field bindings, category support and write access. Ensure the correction and audit use the same project and scope.

---

[← Lesson index](README.md) · [Populate Schedule Fields →](populate-schedule-fields.md)
