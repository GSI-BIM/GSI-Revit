[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/QuantityMenu.png) Quantity

Choose whether to recalculate quantities or preserve existing entries.

**GSI → MEP → HVAC → Quantity**

**GSI → MEP → Plumbing / Fire → Quantity**

Choose **GSI → Start → User Guide** to read this topic in Revit.

[Watch the short video](video/quantity.mp4) · Recorded with an earlier English interface.

## Before you start

Open an editable copy and review GSI_Quantity and GSI_Unit. Both options affect supported model elements throughout the discipline covered by the panel.

## Steps

1. Expand **Quantity** on **GSI → MEP**. Use the menu under **HVAC** for ventilation and heating or the one under **Plumbing / Fire** for water, waste and fire systems. Opening the menu leaves the model unchanged.
2. Use **Overwrite** to recalculate both fields. Choose this when lengths, counts, areas or your allowance percentages have changed and manual entries may be replaced.
3. Use **Fill Blanks** to preserve populated fields. A zero quantity is treated as missing. Review category allowances in the calculation window before clicking **Calculate**.

## Example

| Starting row | Recalculate | Preserve | Pipe row |
| --- | --- | --- | --- |
| 6  /  no unit | Overwrite | Fill Blanks | 6 m |

## Check your result

For a quantity of 6 with a blank unit, Fill Blanks keeps 6.

## What to watch for

If you need to retain intentional zeros, review those rows before running either option. The quantities use metric lengths and areas.

---

[← All tools](README.md) · [Quantity → Overwrite →](overwrite.md)
