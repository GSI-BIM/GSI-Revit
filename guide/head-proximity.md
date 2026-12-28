[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/HeadProximity.png) Nearby Sprinklers

Find sprinkler insertion points within 100 mm of each other in three dimensions.

**GSI → Piping → Fire protection → Nearby Sprinklers**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use placed sprinkler families in the host model.

## Steps

1. Run Nearby Sprinklers.
2. Review the nearest head ID and distance for each result.
3. Click Save CSV to export the visible results.

## Example

| Gap | Action | Pairs | Section |
| --- | --- | --- | --- |
| 25 mm | Nearby Sprinklers | 1 | Piping |

## Check your result

Each affected sprinkler appears once with the neighbour count.

## What to watch for

This searches for possible duplicate placements only. It does not check coverage or fire protection criteria.

---

[← All tools](README.md) · [Sprinkler Elevations →](head-heights.md)
