[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PipeRisers.png) Riser Axes

Group nearly vertical straight pipe segments by plan position and system name.

**GSI → Piping → Pipe coordination → Riser Axes**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the project containing the pipe network to inspect.

## Steps

1. Run Riser Axes.
2. Review the segment count and summed straight length per axis.
3. Click Save CSV to export the visible results.

## Example

| Segments | Action | Length | Section |
| --- | --- | --- | --- |
| 4 | Riser Axes | 12 m | Piping |

## Check your result

Each representative pipe shows the rounded XY axis in internal coordinates and the total segment length.

## What to watch for

The midpoint is rounded to 1 mm. Collinear pipes may be disconnected and small offsets can split groups.

---

[← All tools](README.md) · [Pipe Undersides →](pipe-clearance.md)
