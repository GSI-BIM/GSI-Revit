[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.8/Guide.html)

# ![](icons/Quantity.png) Quantity → Overwrite

Recalculate both GSI_Quantity and GSI_Unit with category allowances.

**GSI → MEP → HVAC → Quantity → Overwrite**

**GSI → MEP → Plumbing / Fire → Quantity → Overwrite**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/overwrite.mp4) · Recorded with an earlier English interface.

## Before you start

Save a copy of any manual entries. Overwrite can replace populated fields throughout the discipline covered by the chosen panel.

## Steps

1. In **GSI → MEP**, on the correct panel, choose **Quantity → Overwrite**. Read the element count and unit in each row. Length is in metres, area in square metres and countable items use ea or set.
2. Set **Allowance, %** for each category. For a 10 m pipe, enter 10 in the length category for a 10% allowance. Commit the cell edit. Use **Reset** to restore the suggested percentages.
3. Click **Calculate** and review the report. Check GSI_Quantity and GSI_Unit together in a schedule.

## Example

| Pipe length | Allowance | Calculate | Quantity |
| --- | --- | --- | --- |
| 10 m | 10% | 10 × 1.10 | 11 m |

## Check your result

A 10 m pipe with a 10% allowance should read **11 m**.

## What to watch for

If the amount looks high, compare the raw length with the category percentage and check that the schedule does not add the allowance a second time.

---

[← All tools](README.md) · [Quantity → Fill Blanks →](fill-blanks.md)
