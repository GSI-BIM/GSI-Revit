[All tools](README.md) · [Detail](README.md#detail) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/CrowdedDimensions.png) Short Dimension Spans

Flag linear dimensions with very little space on paper for the label.

**GSI → Detail → Dimensions → Short Dimension Spans**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the view at its intended issue scale.

## Steps

1. Enter a minimum printed span in millimetres.
2. Review segments below the limit.
3. Show a result and check the text placement.

## Example

| Model span | Action | At 1 to 100 | Section |
| --- | --- | --- | --- |
| 500 mm | Short Dimension Spans | 5 mm | Detail |

## Check your result

At 1 to 100, a length of 500 mm spans 5 mm on paper and falls below an 8 mm limit.

## What to watch for

The calculation uses measured length and view scale. It does not measure the text outline or confirm a collision.

---

[← All tools](README.md) · [Detail Line Style →](line-style.md)
