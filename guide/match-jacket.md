[All tools](README.md) · [Systems](README.md#systems) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/MatchJacket.png) Match Insulation

Copy an existing external layer type and thickness to other insulated runs.

**GSI → Systems → Insulation → Match Insulation**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select one sample and the target rigid runs of the same category. Each needs one external layer.

## Steps

1. Choose the source by its host ID, type and thickness.
2. Compare current and proposed layers in the preview.
3. Select the changes and click Apply.

## Example

| Sample | Action | Target | Section |
| --- | --- | --- | --- |
| 30 mm | Match Insulation | 20 to 30 mm | Systems |

## Check your result

Targets with a 20 mm layer can match a sample with a 30 mm layer. The source stays unchanged.

## What to watch for

Bare runs and matching values are skipped. Pinned, grouped and design option targets are excluded. Use Add Insulation for a bare run.

---

[← All tools](README.md) · [Duct Lining →](lining-check.md)
