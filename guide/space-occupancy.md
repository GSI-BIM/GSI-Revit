[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SpaceOccupancy.png) Space Occupancy

Find how much floor area is available per recorded occupant.

**GSI → Mechanical → Space loads → Space Occupancy**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a host model with MEP spaces. Check the intended phase and space boundaries.

## Steps

1. Run Space Occupancy.
2. Compare space area against the Number of People field.
3. Select a row and click Show to inspect the reported item.

## Example

| Area | Action | People | Section |
| --- | --- | --- | --- |
| 60 m² | Space Occupancy | 6 | Mechanical |

## Check your result

The report distinguishes zero or missing occupancy from a usable density.

## What to watch for

Occupancy may come from a type default. Confirm the source before comparing different space uses.

---

[← All tools](README.md) · [Thermal Demand →](space-loads.md)
