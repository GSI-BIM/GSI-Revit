[All tools](README.md) · [Power](README.md#power) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/MissingPanels.png) Missing Panels

Find host power circuits without base equipment.

**GSI → Power → Circuits → Missing Panels**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check whether the electrical layout is still in progress.

## Steps

1. Open the unassigned circuit report.
2. Identify the load name and terminal count.
3. Select the affected circuits or save a CSV.

## Example

| Circuits | Action | No panel | Section |
| --- | --- | --- | --- |
| 12 | Missing Panels | 2 | Power |

## Check your result

An unassigned lighting group appears with its current loads.

## What to watch for

This report only inspects existing power circuits. Use Uncircuited Devices for missing circuit membership.

---

[← All tools](README.md) · [Stamp Circuits →](stamp-circuits.md)
