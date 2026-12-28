[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SpaceLighting.png) Lighting Demand

Compare actual and design lighting loads and identify discrepancies by space.

**GSI → Mechanical → Space loads → Lighting Demand**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a host model with MEP spaces. Check the intended phase and space boundaries.

## Steps

1. Run Lighting Demand.
2. Search for lighting loads in watts and review the signed difference.
3. Select a row and click Show to inspect the reported item.

## Example

| Design | Action | Actual | Section |
| --- | --- | --- | --- |
| 200 W | Lighting Demand | 195 W | Mechanical |

## Check your result

Each space lists actual lighting power, design power and actual minus design.

## What to watch for

An empty actual field can indicate missing family data or a calculation that has not run.

---

[← All tools](README.md) · [Equipment Demand →](space-power.md)
