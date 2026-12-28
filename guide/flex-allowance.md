[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FlexAllowance.png) Flex Allowance

Compare flexible run length with the direct distance between its ends.

**GSI → Systems → Geometry → Flex Allowance**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select flexible ducts or flexible pipes with a modelled centreline.

## Steps

1. Run Flex Allowance.
2. Compare the routed length with the chord.
3. Inspect the extra distance and percentage for each run.

## Example

| Route | Action | Extra | Section |
| --- | --- | --- | --- |
| 1.2 m | Flex Allowance | 200 mm | Systems |

## Check your result

A 1.2 m route across a 1 m gap has 200 mm of extra length, or 20%.

## What to watch for

The percentage uses the chord as its base. A zero chord has no percentage. The difference describes the current shape and adds no installation allowance.

---

[← All tools](README.md) · [Axis Spacing →](parallel-spacing.md)
