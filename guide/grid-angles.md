[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/GridAngles.png) Grid Rotation

Locate straight grids rotated from internal X and Y axes.

**GSI → Coordination → Datums → Grid Rotation**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. This report reads project-wide data.

## Steps

1. Run Grid Rotation.
2. Read each grid direction and its smallest deviation.
3. Inspect the grids with unexpected small angles.

## Example

| Direction | Action | Deviation | Section |
| --- | --- | --- | --- |
| 89.8° | Grid Rotation | 0.2° | Coordination |

## Check your result

Straight grids over 0.001 degrees off axis are listed.

## What to watch for

Angles use internal axes. Rotated building wings may be intentional.

---

[← All tools](README.md) · [Near Grids →](grid-spacing.md)
