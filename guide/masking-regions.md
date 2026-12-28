[All tools](README.md) · [Health](README.md#health) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/MaskingRegions.png) Masking Regions

Find project masking regions that may obscure drawing information.

**GSI → Health → Graphics → Masking Regions**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use the host project, with a drawing open for visual review.

## Steps

1. Run Masking Regions.
2. Filter by owner view or sheet number.
3. Open that view and inspect the selected mask.

## Example

| Owner | Action | Masks | Section |
| --- | --- | --- | --- |
| Level 2 | Masking Regions | 4 | Health |

## Check your result

Each row identifies an individual masking region and its owner.

## What to watch for

The report checks the masking flag. It excludes ordinary filled regions and masks inside family documents.

---

[← All tools](README.md) · [Group Sizes →](group-sizes.md)
