[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PipeVelocity.png) Pipe Speed Limit

Find pipes whose recorded speed exceeds a chosen review threshold.

**GSI → Piping → Hydraulics → Pipe Speed Limit**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Check the calculation settings for the host piping systems.

## Steps

1. Run Pipe Speed Limit.
2. Choose a speed in metres per second and inspect the highest readings.
3. Select a row and click Show to inspect the reported item.

## Example

| Limit | Action | Speed | Section |
| --- | --- | --- | --- |
| 2 m/s | Pipe Speed Limit | 2.4 m/s | Piping |

## Check your result

Each flagged pipe lists the magnitude of its model velocity and displayed system.

## What to watch for

Thresholds are review choices. The report skips absent velocity readings and does not evaluate compliance.

---

[← All tools](README.md) · [Pipe Loss Rate →](pipe-loss.md)
