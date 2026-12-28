[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ParallelSpacing.png) Axis Spacing

Measure perpendicular axis spacing and longitudinal overlap for two runs.

**GSI → Systems → Geometry → Axis Spacing**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select exactly two straight parallel runs. Either direction is allowed.

## Steps

1. Run Axis Spacing.
2. Read the axis distance, plan component and vertical component.
3. Check the projected overlap before using the measurement.

## Example

| Plan offset | Action | Axis gap | Section |
| --- | --- | --- | --- |
| 500 mm | Axis Spacing | 500 mm | Systems |

## Check your result

Two horizontal runs at the same height and 500 mm apart have a 500 mm plan component.

## What to watch for

The result describes infinite centrelines. Zero projected overlap indicates that their finite lengths share no span. Outer dimensions and insulation are excluded.

---

[← All tools](README.md) · [Jacket Continuity →](insulation-steps.md)
