[All tools](README.md) · [Envelope](README.md#envelope) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/StackedWalls.png) Stacked Wall Parts

Identify component walls inside each stacked wall.

**GSI → Envelope → Wall checks → Stacked Wall Parts**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The report checks all relevant instances across phases, regardless of selection.

## Steps

1. Run Stacked Wall Parts.
2. Find the parent wall and read its component IDs.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Parent | Action | Member | Section |
| --- | --- | --- | --- |
| 710 | Stacked Wall Parts | 712 | Envelope |

## Check your result

Each parent shows its member count and IDs.

## What to watch for

Use Find by ID for individual components.

---

[← All tools](README.md) · [Wall End Joins →](wall-joins.md)
