[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ColumnStacks.png) Column Stacks

Find point-based columns aligned within 2 mm in plan and compare successive model bounds.

**GSI → Structure → Columns → Column Stacks**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select the columns to compare or clear the selection to scan all host structural columns.

## Steps

1. Look for the next column ID in each row.
2. Inspect the vertical gap or overlap of the bounding boxes.
3. Show the chosen rows to compare the instances in the model.

## Example

| Lower top | Action | Next base | Section |
| --- | --- | --- | --- |
| 3.000 m | Column Stacks | 3.025 m | Structure |

## Check your result

Each aligned point-based column lists its next base or Top of stack.

## What to watch for

This is a spatial screen. Review actual geometry, design options and phases. Slanted curve-based columns and missing bounds are excluded. Use a smaller selection above 100,000 pairs.

---

[← All tools](README.md) · [Column Tilt →](column-tilt.md)
