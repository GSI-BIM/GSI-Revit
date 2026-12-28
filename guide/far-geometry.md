[All tools](README.md) · [Health](README.md#health) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FarGeometry.png) Distant Geometry

Find model bounds extending too far from the internal origin on any axis.

**GSI → Health → Geometry → Distant Geometry**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host model. Linked documents are not opened.

## Steps

1. Choose the allowable distance from zero along X, Y and Z.
2. Review the extreme coordinate on each axis in metres.
3. Select an outlier and click Show in a 3D view.

## Example

| Limit | Action | X | Section |
| --- | --- | --- | --- |
| 1 km | Distant Geometry | 1420 m | Health |

## Check your result

Rows are ranked by the largest absolute axis coordinate beyond the threshold.

## What to watch for

The test uses a box around the internal origin. Link instances and large intentional objects may appear. Verify before moving anything.

---

[← All tools](README.md) · [DirectShape Sources →](direct-shapes.md)
