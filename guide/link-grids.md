[All tools](README.md) · [Coordination](README.md#coordination) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/LinkGrids.png) Link Grid Check

Compare same-name straight grids after transforming a link into the host.

**GSI → Coordination → Linked models → Link Grid Check**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Load the relevant Revit link before starting.

## Steps

1. Run Link Grid Check.
2. Choose a loaded link placement.
3. Review missing names, angular differences and perpendicular offsets.

## Example

| Grid | Action | Offset | Section |
| --- | --- | --- | --- |
| B | Link Grid Check | 8 mm | Coordination |

## Check your result

Parallel straight grids return absolute offsets in millimetres.

## What to watch for

The calculation uses infinite axes. Curved grids require manual checking.

---

[← All tools](README.md) · [Link Worksets →](link-worksets.md)
