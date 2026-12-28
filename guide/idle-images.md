[All tools](README.md) · [Health](README.md#health) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/IdleImages.png) Unplaced Images

Identify image types with no direct drawing placements.

**GSI → Health → Graphics → Unplaced Images**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project and check any use of image parameters separately.

## Steps

1. Run Unplaced Images.
2. Review the source resolution and image type names.
3. Save the candidate list before checking parameter use.

## Example

| Source | Action | Placements | Section |
| --- | --- | --- | --- |
| Old render | Unplaced Images | 0 | Health |

## Check your result

A row appears only when no ImageInstance refers to that type.

## What to watch for

Images may be used by a parameter, schedule or family. The report never deletes a type.

---

[← All tools](README.md) · [Regions by View →](region-density.md)
