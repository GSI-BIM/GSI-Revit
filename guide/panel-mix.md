[All tools](README.md) · [Envelope](README.md#envelope) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PanelMix.png) Panel Type Mix

Count distinct infill types on each curtain wall.

**GSI → Envelope → Curtain walls → Panel Type Mix**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The report checks all relevant instances across phases, regardless of selection.

## Steps

1. Run Panel Type Mix.
2. Review the quantities next to the type names.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Glass | Action | Solid | Section |
| --- | --- | --- | --- |
| 12 | Panel Type Mix | 3 | Envelope |

## Check your result

Each host lists panel counts grouped by type ID.

## What to watch for

Replacement walls and doors may also occupy panel cells.

---

[← All tools](README.md) · [Mullion Lengths →](mullion-runs.md)
