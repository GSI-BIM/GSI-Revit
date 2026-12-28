[All tools](README.md) · [Envelope](README.md#envelope) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/WallReferences.png) Wall Reference Lines

Audit the location line used when positioning basic walls.

**GSI → Envelope → Wall checks → Wall Reference Lines**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The report checks all relevant instances across phases, regardless of selection.

## Steps

1. Run Wall Reference Lines.
2. Filter by the reference line and inspect inconsistent choices.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Line | Action | Type | Section |
| --- | --- | --- | --- |
| Core | Wall Reference Lines | Brick | Envelope |

## Check your result

Each basic wall lists its location line and type.

## What to watch for

Flipping a wall may change which physical side is exterior.

---

[← All tools](README.md) · [Curtain Grid Counts →](curtain-layouts.md)
