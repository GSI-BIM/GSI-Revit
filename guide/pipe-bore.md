[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PipeBore.png) Nominal vs Bore

Compare the actual inside flow area with a circle based on nominal pipe diameter.

**GSI → Piping → Pipe fabrication → Nominal vs Bore**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use rigid host pipes. Placeholders and flexible pipes are excluded.

## Steps

1. Run Nominal vs Bore.
2. Inspect bore diameter and the actual to nominal area percentage.
3. Click Save CSV to export the visible results.

## Example

| Nominal | Action | Inside | Section |
| --- | --- | --- | --- |
| 100 mm | Nominal vs Bore | 90 mm | Piping |

## Check your result

The area ratio is the square of inside diameter divided by nominal diameter, expressed as a percentage.

## What to watch for

Nominal size is a designation. This ratio alone cannot establish capacity or indicate a defect.

---

[← All tools](README.md) · [Drain Direction →](drain-direction.md)
