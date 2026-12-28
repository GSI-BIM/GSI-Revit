[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/HydraulicSize.png) Hydraulic Diameter

Compare hydraulic diameters of rigid round and rectangular ducts.

**GSI → Mechanical → Duct analysis → Hydraulic Diameter**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use rigid host ducts. Placeholders and flexible ducts are excluded.

## Steps

1. Run Hydraulic Diameter.
2. Read the section dimensions and hydraulic diameter.
3. Click Save CSV to export the visible results.

## Example

| Section | Action | Diameter | Section |
| --- | --- | --- | --- |
| 600 × 300 mm | Hydraulic Diameter | 400 mm | Mechanical |

## Check your result

Round ducts use the model diameter. Rectangles use twice the side product divided by the side sum.

## What to watch for

Oval and unavailable sections are identified. Internal lining is excluded.

---

[← All tools](README.md) · [Duct Loss Rate →](duct-pressure.md)
