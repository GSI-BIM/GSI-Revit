[All lessons](README.md) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.2.0-preview.2/Guide.html)

# ![](icons/Quantity.png) Quantity

Choose whether to recalculate quantities or preserve existing entries.

**GSI → Mode → HVAC   /   Parameters → Quantity**

**GSI → Mode → Plumbing / Fire   /   Parameters → Quantity**

[Download the 0:21 video example](https://github.com/GSI-BIM/GSI-Revit/raw/v0.2.0-preview.2/guide/video/quantity.mp4) · English on-screen instructions, no audio.

## Before you start

Open an editable copy and review GSI_Quantity and GSI_Unit. Both options work across the active discipline’s supported model elements.

## Steps

1. Open **Quantity** in **HVAC** or **Plumbing / Fire**. Opening the menu just exposes the two calculation choices.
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

[← Lesson index](README.md) · [Quantity → Overwrite →](overwrite.md)
