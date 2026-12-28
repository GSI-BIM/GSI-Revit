[All tools](README.md) · [Detail](README.md#detail) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/TagTargets.png) Tagged Elements

Find the local elements referenced by selected independent tags.

**GSI → Detail → Tags → Tagged Elements**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select one or more independent tags attached to host model elements.

## Steps

1. Run Tagged Elements.
2. Review the element and its referencing tag IDs.
3. Select the elements or show a result.

## Example

| Selected tags | Action | Local targets | Section |
| --- | --- | --- | --- |
| 2 | Tagged Elements | 1 | Detail |

## Check your result

Two tags on one local element produce one target row with both tag IDs.

## What to watch for

Orphaned tags and linked targets are skipped. Room and space tags are separate Revit classes.

---

[← All tools](README.md) · [Missing Tags →](untagged-items.md)
