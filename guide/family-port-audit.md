[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FamilyPortAudit.png) Family Port Check

Identify family instances with coincident or nonpositive mechanical connector dimensions.

**GSI → Systems → Ports → Family Port Check**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the host model for loaded piping and ventilation families.

## Steps

1. Run Family Port Check.
2. Review the affected port numbers and defect descriptions.
3. Inspect the family before deciding whether to edit it.

## Example

| Port | Action | Fault | Section |
| --- | --- | --- | --- |
| 3 | Family Port Check | Zero radius | Systems |

## Check your result

Coincident same-domain ends within 0.1 mm and invalid standard profiles are flagged.

## What to watch for

Overlapping ports can be intentional. Only end connectors for piping and HVAC are compared.

---

[← All tools](README.md) · [Port Schedule →](port-schedule.md)
