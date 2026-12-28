[All tools](README.md) · [Building](README.md#building) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/MaterialOwners.png) Find Material Uses

Locate model elements that use a chosen material as geometry or paint.

**GSI → Building → Materials → Find Material Uses**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

The search covers all view-independent model instances in the host project and can take time on large files.

## Steps

1. Choose a project material.
2. Review geometry, paint or combined assignments.
3. Use Select or Show to inspect the owners.

## Example

| Material | Action | Use | Section |
| --- | --- | --- | --- |
| Blue enamel | Find Material Uses | Paint | Building |

## Check your result

Each owner appears once with its assignment type and level.

## What to watch for

No matches means Revit exposed no relevant model instances. Materials can still be referenced by unused types or other settings.

---

[← All tools](README.md) · [Missing Material Class →](unclassified-materials.md)
