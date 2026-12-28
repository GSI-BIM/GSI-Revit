[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PipeReynolds.png) Reynolds Ranking

Rank pipe runs using Reynolds numbers already stored by Revit.

**GSI → Piping → Hydraulics → Reynolds Ranking**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the calculation settings for the host piping systems.

## Steps

1. Run Reynolds Ranking.
2. Review the largest dimensionless values and missing readings.
3. Click Save CSV to export the visible results.

## Example

| System | Action | Reynolds | Section |
| --- | --- | --- | --- |
| CHW | Reynolds Ranking | 34000 | Piping |

## Check your result

Available values are sorted from highest to lowest with pipe system names.

## What to watch for

No flow regime is inferred. Compare with the approved calculation settings for the fluid.

---

[← All tools](README.md) · [Fluid Consistency →](pipe-fluids.md)
