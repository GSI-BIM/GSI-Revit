[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ColumnTilt.png) Column Tilt

Measure deviation from vertical for structural columns with a bounded location curve.

**GSI → Structure → Columns → Column Tilt**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select structural columns or clear the selection to check the host project.

## Steps

1. Review the angle from vertical.
2. Compare the horizontal endpoint shift and vertical rise.
3. Choose Show to inspect an axis in the model.

## Example

| Rise | Action | Plan shift | Section |
| --- | --- | --- | --- |
| 3 m | Column Tilt | 90 mm | Structure |

## Check your result

A vertical line axis has zero plan shift and a zero angle from vertical.

## What to watch for

Point-based families have no bounded location curve and are identified separately. The calculation uses the endpoint chord.

---

[← All tools](README.md) · [Column Rotation →](column-orientation.md)
