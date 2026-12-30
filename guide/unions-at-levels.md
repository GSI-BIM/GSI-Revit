[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/DuctFloorUnion.png) Unions at Levels

Split vertical rectangular ducts at levels and insert compatible unions.

**GSI → MEP → Ductwork → Unions at Levels**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/unions-at-levels.mp4) · Recorded with an earlier English interface.

## Before you start

Save a test copy. Prepare a rectangular duct union in the project or an RFA file. GSI does not supply a family.

## Steps

1. Select a vertical rectangular duct that crosses a level. Choose the selection scope for the first run. With the entire model scope, GSI checks all eligible risers.
2. Click **Check** and choose a compatible union type. Review the level intersections, duct sections and family dimensions. Exclude unwanted rows in the preview.
3. Click **Install** and inspect the new connections. Check the resulting segments in a section view. Splitting a duct can change element IDs and quantities.

## Example

| Riser | Crossing | Install | Inspect |
| --- | --- | --- | --- |
| 400 × 200 mm | Level 02 | 1 union | 2 segments |

## Check your result

A single valid crossing should have a union at the level.

## What to watch for

If nothing is proposed, check verticality, shape and actual intersections. Rerun **GSI → Data → Parameters → Write Element IDs** and **GSI → MEP → HVAC → Quantity** after accepting the changes.

---

[← All tools](README.md) · [Write Element IDs →](write-element-ids.md)
