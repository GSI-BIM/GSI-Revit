[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SpaceZones.png) Zone Totals

Aggregate MEP space area, occupants and actual supply by recorded zone name.

**GSI → Mechanical → Space loads → Zone Totals**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a host model with MEP spaces. Check the intended phase and space boundaries.

## Steps

1. Run Zone Totals.
2. Filter by zone and review the listed count of spaces.
3. Select a row and click Show to inspect the reported item.

## Example

| Spaces | Action | Supply | Section |
| --- | --- | --- | --- |
| 5 | Zone Totals | 870 m³/h | Mechanical |

## Check your result

The first space in each zone represents its group and totals include the number of missing fields.

## What to watch for

Zones with identical text share one row. Check project phases before interpreting totals.

---

[← All tools](README.md) · [Air Budget →](space-air-check.md)
