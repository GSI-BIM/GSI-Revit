[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ColumnOrientation.png) Column Rotation

Check the plan orientation of structural column families relative to the model X axis.

**GSI → Structure → Columns → Column Rotation**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select structural columns or clear the selection to check all host structural columns.

## Steps

1. Look for the insertion angle or hand direction label.
2. Compare rotations in degrees counterclockwise from X.
3. Select a group and click Show to inspect the family orientations.

## Example

| Insertion | Action | Direction | Section |
| --- | --- | --- | --- |
| 90° | Column Rotation | Model Y | Structure |

## Check your result

The result lists angles between 0 and 360 degrees.

## What to watch for

For curve-based families the angle uses the plan projection of Hand Orientation. The family axis can differ from visible geometry.

---

[← All tools](README.md) · [Mark by Grid →](column-grid-marks.md)
