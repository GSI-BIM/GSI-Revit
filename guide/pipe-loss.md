[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PipeLoss.png) Pipe Loss Rate

Rank rigid pipe runs by the magnitude of recorded pressure loss per metre.

**GSI → Piping → Hydraulics → Pipe Loss Rate**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the calculation settings for the host piping systems.

## Steps

1. Run Pipe Loss Rate.
2. Compare individual loss rates against run lengths.
3. Click Save CSV to export the visible results.

## Example

| Loss | Action | Length | Section |
| --- | --- | --- | --- |
| 120 Pa | Pipe Loss Rate | 3 m | Piping |

## Check your result

Each pipe lists pressure drop and length with the resulting pascals per metre.

## What to watch for

Fittings and accessories are excluded. The underlying pressure drop must be calculated in the model.

---

[← All tools](README.md) · [Idle Pipes →](pipe-flow-gaps.md)
