[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PipeWalls.png) Pipe Wall Thickness

Derive pipe wall thickness from the modelled inside and outside diameters.

**GSI → Piping → Pipe fabrication → Pipe Wall Thickness**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use rigid host pipes. Placeholders and flexible pipes are excluded.

## Steps

1. Run Pipe Wall Thickness.
2. Check diameter pairs and investigate invalid sections.
3. Click Save CSV to export the visible results.

## Example

| Outside | Action | Inside | Section |
| --- | --- | --- | --- |
| 110 mm | Pipe Wall Thickness | 100 mm | Piping |

## Check your result

The reported thickness is half the difference between outside and inside diameters.

## What to watch for

Both diameters must be positive and the outside diameter must be larger. Coatings are excluded.

---

[← All tools](README.md) · [Pipe Surface Area →](pipe-skin.md)
