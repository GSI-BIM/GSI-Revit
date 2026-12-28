[All tools](README.md) · [Views](README.md#views) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/MatchCrop.png) Match Plan Crop

Apply the active plan’s rectangular crop across parallel plans.

**GSI → Views → Standards → Match Plan Crop**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the source plan and turn on a rectangular model crop. Use matching orientations.

## Steps

1. Check that the source crop covers the intended area.
2. Pick plans without templates, dependents or scope boxes.
3. Confirm the plan names to enable and match their model crops.

## Example

| Source plan | Action | Same extent | Section |
| --- | --- | --- | --- |
| Level 01 | Match Plan Crop | Level 02 | Views |

## Check your result

Targets frame the same area at their own levels. Their view ranges stay unchanged.

## What to watch for

Split and sketched crops are excluded. Review annotation crops separately.

---

[← All tools](README.md) · [Focus in 3D →](focus-in3-d.md)
