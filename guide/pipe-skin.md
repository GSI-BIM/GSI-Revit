[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PipeSkin.png) Pipe Surface Area

Estimate the external cylindrical area of rigid pipe by system for finish quantities.

**GSI → Piping → Pipe fabrication → Pipe Surface Area**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use rigid host pipes. Placeholders and flexible pipes are excluded.

## Steps

1. Run Pipe Surface Area.
2. Review each system total and the number of omitted runs.
3. Select a row and click Show to inspect the reported item.

## Example

| Length | Action | Outside | Section |
| --- | --- | --- | --- |
| 10 m | Pipe Surface Area | 100 mm | Piping |

## Check your result

Valid pipe lengths are multiplied by outside diameter and pi, then summed by system.

## What to watch for

Fittings, end faces, overlaps and insulation are excluded. Verify the takeoff against the specification.

---

[← All tools](README.md) · [Pipe Invert Ends →](pipe-invert.md)
