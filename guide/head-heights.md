[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/HeadHeights.png) Sprinkler Elevations

Review the insertion elevation of each sprinkler relative to its level and the model origin.

**GSI → Piping → Fire protection → Sprinkler Elevations**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use placed sprinkler families in the host model.

## Steps

1. Run Sprinkler Elevations.
2. Compare the absolute and level-relative values in millimetres.
3. Select a row and click Show to inspect the reported item.

## Example

| Level | Action | Offset | Section |
| --- | --- | --- | --- |
| L2 | Sprinkler Elevations | 3100 mm | Piping |

## Check your result

Each head with a point location lists its internal elevation and available level offset.

## What to watch for

Check the family origin before comparing head positions. This is a coordinate check only.

---

[← All tools](README.md) · [Area per Sprinkler →](head-density.md)
