[All tools](README.md) · [Piping](README.md#piping) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/PipeCrossings.png) Pipe Crossing Gaps

Screen straight pipes with intersecting plan axes for small vertical gaps.

**GSI → Piping → Pipe coordination → Pipe Crossing Gaps**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the project containing the pipe network to inspect.

## Steps

1. Run Pipe Crossing Gaps.
2. Review the nearest estimated gap and the other pipe ID at each flagged crossing.
3. Click Save CSV to export the visible results.

## Example

| Axis difference | Action | Gap | Section |
| --- | --- | --- | --- |
| 130 mm | Pipe Crossing Gaps | 30 mm | Piping |

## Check your result

Each affected pipe lists its smallest estimated gap below 100 mm and crossing count.

## What to watch for

For horizontal straight runs only. Endpoints, parallel axes, insulation, fittings and links are excluded. Inspect actual solids separately.

---

[← All tools](README.md) · [Text Fonts →](font-inventory.md)
