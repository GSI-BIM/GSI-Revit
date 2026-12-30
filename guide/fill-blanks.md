[All tools](README.md) · [MEP](README.md#mep) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/QuantityFillMissing.png) Quantity → Fill Blanks

Complete missing quantities and units independently.

**GSI → MEP → HVAC → Quantity → Fill Blanks**

**GSI → MEP → Plumbing / Fire → Quantity → Fill Blanks**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/fill-blanks.mp4) · Recorded with an earlier English interface.

## Before you start

Check for intentional zeros first. GSI treats zero as a missing quantity in this calculation.

## Steps

1. In **GSI → MEP**, on the correct panel, choose **Quantity → Fill Blanks**. Find a sample pipe with a nonzero quantity and a blank unit. Note the existing value.
2. Check the unit and allowance for each category. Use a 0% allowance where you want the measured value. Check the proposed units against existing entries.
3. Click **Calculate** and review the two fields. A missing amount is calculated even when a unit exists. A missing unit can be filled while the existing amount remains in place.

## Example

| GSI_Quantity | GSI_Unit | Calculate | After |
| --- | --- | --- | --- |
| 6 | Empty | Fill Blanks | 6 m |

## Check your result

A pipe with quantity **6** and no unit should now show **6 m**.

## What to watch for

For stale nonzero quantities after geometry changes, review the affected categories and use Overwrite only if replacement is intended.

---

[← All tools](README.md) · [Create Schedule →](create-schedule.md)
