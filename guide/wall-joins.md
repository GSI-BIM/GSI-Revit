[All tools](README.md) · [Envelope](README.md#envelope) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/WallJoins.png) Wall End Joins

Locate basic walls with disallowed joins at either end.

**GSI → Envelope → Wall checks → Wall End Joins**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The report checks all relevant instances across phases, regardless of selection.

## Steps

1. Run Wall End Joins.
2. Compare start and end states on the suspect walls.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Start | Action | End | Section |
| --- | --- | --- | --- |
| Allowed | Wall End Joins | Blocked | Envelope |

## Check your result

Only basic walls with one or more disallowed joins appear.

## What to watch for

An allowed end may still have no intersecting wall.

---

[← All tools](README.md) · [Wall Reference Lines →](wall-references.md)
