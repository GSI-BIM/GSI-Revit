[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RunElevations.png) Run Elevations

Read both centreline end heights relative to one chosen level.

**GSI → Systems → Geometry → Run Elevations**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select runs whose elevations you want to compare.

## Steps

1. Choose the common reference level.
2. Compare the A and B offsets in millimetres.
3. Review the elevation difference for each run.

## Example

| A and B | Action | Change | Section |
| --- | --- | --- | --- |
| 2400 mm | Run Elevations | 0 mm | Systems |

## Check your result

A run with its centreline 2.4 m above the level at both ends shows zero change.

## What to watch for

A and B follow the stored curve order and can be opposite to flow. These heights describe the axis. They exclude the outside radius and insulation.

---

[← All tools](README.md) · [Duct Aspect Ratio →](aspect-check.md)
