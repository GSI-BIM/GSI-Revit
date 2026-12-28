[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PipeClearance.png) Pipe Undersides

Rank the lowest exterior bounds of rigid pipes above their assigned levels.

**GSI → Piping → Pipe coordination → Pipe Undersides**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the project containing the pipe network to inspect.

## Steps

1. Run Pipe Undersides.
2. Review the lowest offsets and identify missing reference levels.
3. Select a row and click Show to inspect the reported item.

## Example

| Level | Action | Underside | Section |
| --- | --- | --- | --- |
| L2 | Pipe Undersides | 2310 mm | Piping |

## Check your result

Each pipe lists a level-relative offset in millimetres using its lower bounding face.

## What to watch for

This is a preliminary geometric check. Insulation, supports, linked floors and floor finishes require separate inspection.

---

[← All tools](README.md) · [Accessory Register →](pipe-accessories.md)
