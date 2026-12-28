[All tools](README.md) · [Mechanical](README.md#mechanical) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DuctPressure.png) Duct Loss Rate

Rank rigid ducts by the magnitude of their pressure drop per metre.

**GSI → Mechanical → Duct analysis → Duct Loss Rate**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use rigid host ducts. Placeholders and flexible ducts are excluded.

## Steps

1. Run Duct Loss Rate.
2. Read the pressure drop, run length and loss rate.
3. Select a row and click Show to inspect the reported item.

## Example

| Loss | Action | Length | Section |
| --- | --- | --- | --- |
| 12 Pa | Duct Loss Rate | 6 m | Mechanical |

## Check your result

Ducts with the greatest recorded loss per metre appear first.

## What to watch for

Enable calculations for the system. Missing values are listed separately from true zero losses.

---

[← All tools](README.md) · [Idle Ducts →](duct-flow-gaps.md)
