[All tools](README.md) · [Building](README.md#building) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/GridBays.png) Grid Spacing

Check the perpendicular spacing of consecutive parallel grids.

**GSI → Building → Datums → Grid Spacing**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

The host project needs at least two parallel straight grids.

## Steps

1. Choose one grid as the direction reference.
2. Review the sorted grid names and each spacing.
3. Select grids with unexpected gaps for inspection.

## Example

| Grid pair | Action | Spacing | Section |
| --- | --- | --- | --- |
| A → B | Grid Spacing | 6000 mm | Building |

## Check your result

Each row after the first shows the gap to the preceding grid.

## What to watch for

Measurements use extended lines. Curved and non-parallel grids are excluded.

---

[← All tools](README.md) · [Pin Grids and Levels →](pin-datums.md)
