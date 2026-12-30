[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/SystemName.png) System Name

Normalise system names for grouping in a schedule.

**GSI → MEP → HVAC → System Name**

**GSI → MEP → Plumbing / Fire → System Name**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/system-name.mp4) · Recorded with an earlier English interface.

## Before you start

Save a working copy. Choose the **HVAC** or **Plumbing / Fire** panel on **GSI → MEP**. Each button updates eligible elements across the host model.

## Steps

1. Inspect one system name, such as **AHU-01 (Lobby)**. Check the assignments in Revit before you run the tool. In HVAC, an unassigned element can lose a previously stored GSI system name.
2. Click **System Name** and wait for the update. In Plumbing / Fire, GSI skips elements where it cannot confirm a supported system. Malformed parentheses can also cause a skip.
3. Review **GSI_SystemName** on an element in the system. Compare the original system name and the value used for schedule grouping.

## Example

| Revit system | Run | Field | Section |
| --- | --- | --- | --- |
| AHU-01 (Lobby) | System Name | GSI_SystemName | MEP |

## Check your result

The example groups under **AHU-01**.

## What to watch for

For an unexpected result, check system classification, connectivity and punctuation in the original name. Fix the source and run the command again.

---

[← All tools](README.md) · [Sort Order →](sort-order.md)
