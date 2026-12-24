[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.4/Guide.html)

# ![](icons/SystemName.png) System Name

Normalise system names for grouping in a schedule.

**GSI → Mode → HVAC   /   Parameters → System Name**

**GSI → Mode → Plumbing / Fire   /   Parameters → System Name**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the active mode and save a working copy. The command updates eligible elements across the host model.

## Steps

1. Inspect one system name, such as **AHU-01 (Lobby)**. Check the assignments in Revit before you run the tool. In HVAC, an unassigned element can lose a previously stored GSI system name.
2. Click **System Name** and wait for the update. In Plumbing / Fire, GSI skips elements where it cannot confirm a supported system. Malformed parentheses can also cause a skip.
3. Review **GSI_SystemName** on an element in the system. Compare the original system name and the value used for schedule grouping.

## Example

| Revit system | Run | Field | Group |
| --- | --- | --- | --- |
| AHU-01 (Lobby) | System Name | GSI_SystemName | AHU-01 |

## Check your result

The example groups under **AHU-01**.

## What to watch for

For an unexpected result, check system classification, connectivity and punctuation in the original name. Fix the source and run the command again.

---

[← Lesson index](README.md) · [Sort Order →](sort-order.md)
