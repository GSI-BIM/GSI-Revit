[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/GridSpacing.png) Near Grids

Locate nearly coincident parallel straight grids across the model.

**GSI → Coordination → Datums → Near Grids**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. This report reads project-wide data.

## Steps

1. Run Near Grids.
2. Read each second grid and perpendicular distance.
3. Check whether each close pair is intentional.

## Example

| Distance | Action | Limit | Section |
| --- | --- | --- | --- |
| 4 mm | Near Grids | 10 mm | Coordination |

## Check your result

Pairs no more than 10 mm apart are shown once.

## What to watch for

The check uses infinite axes. Curved lines and grid extents are excluded.

---

[← All tools](README.md) · [Missing Floor Plans →](plan-coverage.md)
