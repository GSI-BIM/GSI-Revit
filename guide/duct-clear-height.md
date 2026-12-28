[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DuctClearHeight.png) Duct Undersides

Find the lowest model bounding edge of each duct above its reference level.

**GSI → Mechanical → Duct analysis → Duct Undersides**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use rigid host ducts. Placeholders and flexible ducts are excluded.

## Steps

1. Run Duct Undersides.
2. Review the rows from the lowest to the highest edge.
3. Select a row and click Show to inspect the reported item.

## Example

| Level | Action | Underside | Section |
| --- | --- | --- | --- |
| L1 | Duct Undersides | 2550 mm | Mechanical |

## Check your result

Each available level offset is shown in millimetres.

## What to watch for

This is a model bounding extent. Check insulation, ceilings and floor finishes separately.

---

[← All tools](README.md) · [Vertical Duct Totals →](duct-rises.md)
