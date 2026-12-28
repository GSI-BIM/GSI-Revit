[All tools](README.md) · [Manage](README.md#manage) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/LinkOverlaps.png) Stacked Links

Find repeated placements of one Revit link type.

**GSI → Manage → Revit links → Stacked Links**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project.

## Steps

1. Check the paired instance IDs.
2. Locate each candidate in the model.
3. Compare the placements before making changes.

## Example

| Type | Action | Placements | Section |
| --- | --- | --- | --- |
| Core | Stacked Links | 2 coincident | Manage |

## Check your result

Matching placements appear with their counterpart IDs.

## What to watch for

The check uses a 1 mm origin tolerance and matching orientation. Nothing is deleted.

---

[← All tools](README.md) · [Compare Link Levels →](link-levels.md)
