[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/DuctFloorUnion.png) Unions at Levels

Split vertical rectangular ducts at levels and insert compatible unions.

**GSI → Mode → HVAC   /   Parameters → Unions at Levels**

[Download the 0:21 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/unions-at-levels.mp4) · English on-screen instructions, no audio.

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

If nothing is proposed, check verticality, shape and actual intersections. Rerun Write Element IDs and Quantity after accepting the changes.

---

[← Lesson index](README.md) · [Write Element IDs →](write-element-ids.md)
