[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DuctRises.png) Vertical Duct Totals

Total nearly vertical straight duct lengths by displayed system name.

**GSI → Mechanical → Duct analysis → Vertical Duct Totals**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use rigid host ducts. Placeholders and flexible ducts are excluded.

## Steps

1. Run Vertical Duct Totals.
2. Review the count, total length and representative duct for each system.
3. Click Save CSV to export the visible results.

## Example

| System | Action | Length | Section |
| --- | --- | --- | --- |
| EA-2 | Vertical Duct Totals | 19 m | Mechanical |

## Check your result

Only runs with at most 1 mm horizontal drift and more than 1 mm vertical travel are included.

## What to watch for

The total omits fittings and offsets. System names are grouped as displayed.

---

[← All tools](README.md) · [Equipment by Space →](equipment-spaces.md)
