[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/EquipmentClearance.png) Equipment Overlaps

Find mechanical equipment pairs with positive overlap of their three model bounding extents.

**GSI → Mechanical → Equipment → Equipment Overlaps**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the project containing the mechanical equipment instances.

## Steps

1. Run Equipment Overlaps.
2. Check the intersecting unit IDs and pair counts.
3. Select a row and click Show to inspect the reported item.

## Example

| Units | Action | Overlaps | Section |
| --- | --- | --- | --- |
| 2 | Equipment Overlaps | 1 | Mechanical |

## Check your result

Each affected unit lists its neighbouring candidates.

## What to watch for

This is a preliminary bounding check. Verify actual solids and required access zones in Revit.

---

[← All tools](README.md) · [Pipe Wall Thickness →](pipe-walls.md)
