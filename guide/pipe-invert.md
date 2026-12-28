[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PipeInvert.png) Pipe Invert Ends

Review internal bottom elevations at both ends of straight nonvertical pipes.

**GSI → Piping → Pipe fabrication → Pipe Invert Ends**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use rigid host pipes. Placeholders and flexible pipes are excluded.

## Steps

1. Run Pipe Invert Ends.
2. Compare start and end levels and check the absolute drop.
3. Click Save CSV to export the visible results.

## Example

| Start | Action | End | Section |
| --- | --- | --- | --- |
| 210 mm | Pipe Invert Ends | 180 mm | Piping |

## Check your result

The calculation projects the inner radius vertically at each normal cross section and subtracts it from the axis elevation.

## What to watch for

Values use internal Z. Endpoint order follows geometry and may differ from flow direction.

---

[← All tools](README.md) · [Segment Quantities →](pipe-segments.md)
