[All tools](README.md) · [Building](README.md#building) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/MaterialTotals.png) Material Takeoff

Total the area and volume of one material within a selection.

**GSI → Building → Materials → Material Takeoff**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select model elements. Avoid selecting both parts and their original hosts.

## Steps

1. Choose a material from the selection if asked.
2. Review its area and volume in the heading.
3. Inspect or export the element contributions.

## Example

| Material | Action | Volume | Section |
| --- | --- | --- | --- |
| Concrete | Material Takeoff | 12.5 m³ | Building |

## Check your result

The result includes quantities from geometry and material layers.

## What to watch for

Paint is excluded. Revit may return zero for unsupported measurements. These are model quantities without waste factors.

---

[← All tools](README.md) · [Paint Area →](painted-faces.md)
