[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/BendAngles.png) Bend Angles

Measure changes of direction from the port axes of selected fittings.

**GSI → Systems → Geometry → Bend Angles**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select fittings on ducts, pipes, conduits or cable trays.

## Steps

1. Run Bend Angles.
2. Compare the reported deflections in degrees.
3. Select the unexpected bends and inspect their orientation.

## Example

| Port axes | Action | Deflection | Section |
| --- | --- | --- | --- |
| Perpendicular | Bend Angles | 90° | Systems |

## Check your result

A fitting with perpendicular connector axes has a 90° deflection.

## What to watch for

The calculation uses exactly two physical end ports and their outward normals. Straight-through deflections below 0.1° are omitted. A custom family may use different port orientations.

---

[← All tools](README.md) · [Flex Allowance →](flex-allowance.md)
