[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/AspectCheck.png) Duct Aspect Ratio

Find rectangular ducts above a chosen side ratio.

**GSI → Systems → Geometry → Duct Aspect Ratio**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select rigid rectangular ducts and obtain the project ratio limit.

## Steps

1. Enter the maximum long side divided by the short side.
2. Read the dimensions and ratio for each flagged duct.
3. Inspect the listed segments in the model.

## Example

| Size | Action | Ratio | Section |
| --- | --- | --- | --- |
| 1000 × 200 | Duct Aspect Ratio | 5 to 1 | Systems |

## Check your result

A 1000 × 200 mm duct exceeds an example maximum ratio of 4.

## What to watch for

Width and height can be interchanged. A duct exactly at the limit is excluded. Round, oval and flexible ducts are skipped. The example limit is not a design standard.

---

[← All tools](README.md) · [Bend Angles →](bend-angles.md)
