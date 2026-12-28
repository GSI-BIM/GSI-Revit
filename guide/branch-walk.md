[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/BranchWalk.png) Follow Branch

Identify a branch without following every outlet at a junction.

**GSI → Systems → Routes → Follow Branch**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select one unbranched pipe, duct, conduit or cable tray between junctions.

## Steps

1. Run Follow Branch.
2. Check the rows marked Boundary.
3. Select the branch or export the rows.

## Example

| Last fitting | Action | Walk stops | Section |
| --- | --- | --- | --- |
| Tee | Follow Branch | At tee | Systems |

## Check your result

A tee at the end of the branch appears as a boundary. The other branches are excluded.

## What to watch for

The walk ends at equipment and includes the first run or fitting with over two physical ports or neighbours. Length includes boundary runs and excludes fittings.

---

[← All tools](README.md) · [Route Islands →](route-islands.md)
