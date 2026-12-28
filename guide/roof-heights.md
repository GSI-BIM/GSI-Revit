[All tools](README.md) · [Envelope](README.md#envelope) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/RoofHeights.png) Roof Elevations

Check the lowest and highest bounds of each roof.

**GSI → Envelope → Roofs → Roof Elevations**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project. The report checks all relevant instances across phases, regardless of selection.

## Steps

1. Run Roof Elevations.
2. Compare the top and bottom elevations to the internal origin.
3. Inspect the matching rows or use Save CSV to export the report.

## Example

| Bottom | Action | Top | Section |
| --- | --- | --- | --- |
| 6 m | Roof Elevations | 9 m | Envelope |

## Check your result

Roof boxes show lower Z, upper Z and vertical span.

## What to watch for

Bounding boxes may include non-solid geometry.

---

[← All tools](README.md) · [Roof Layers →](roof-build-up.md)
