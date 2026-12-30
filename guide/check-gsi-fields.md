[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.8/Guide.html)

# ![](icons/GsiAudit.png) Check GSI Fields

Check selected GSI fields on mechanical and plumbing elements.

**GSI → QA → Coordination → Check GSI Fields**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/check-gsi-fields.mp4) · Recorded with an earlier English interface.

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

[← All tools](README.md) · [Populate Schedule Fields →](populate-schedule-fields.md)
