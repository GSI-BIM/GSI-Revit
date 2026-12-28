[All tools](README.md) · [Structure](README.md#structure) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/BeamSlopes.png) Beam Slopes

Compare framing axis angles, plan runs and signed changes in elevation.

**GSI → Structure → Framing → Beam Slopes**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select framing or clear the selection to examine all host framing.

## Steps

1. Review the slope from horizontal.
2. Compare end elevation minus start elevation with plan run.
3. Select rows to locate members or export CSV.

## Example

| Rise | Action | Run | Section |
| --- | --- | --- | --- |
| 100 mm | Beam Slopes | 5 m | Structure |

## Check your result

An axis rising 100 mm over a 5 m plan run reads 2%.

## What to watch for

The sign follows the stored curve direction. Curved members use the endpoint chord. Geometric offsets and physical end cuts can differ.

---

[← All tools](README.md) · [Framing Usage →](beam-usage.md)
