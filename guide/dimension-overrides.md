[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/DimensionOverrides.png) Dimension Overrides

Find dimension values replaced with custom text, including edits in individual segments.

**GSI → QA → Model checks → Dimension Overrides**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project and identify a view containing dimensions you want to check.

## Steps

1. Run Dimension Overrides.
2. Search by the owner view or replacement text.
3. Review the segment numbers and the original drawing.

## Example

| Segment | Action | Replacement | Section |
| --- | --- | --- | --- |
| 2 | Dimension Overrides | Varies | QA |

## Check your result

If the second segment is overridden, its row shows #2 and the replacement text.

## What to watch for

Prefix and suffix text alone do not replace the value. Spot dimensions are excluded. A whitespace label indicates a replacement made entirely of spaces.

---

[← All tools](README.md) · [Room and Space Issues →](spatial-issues.md)
