[All tools](README.md) · [Detail](README.md#detail) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/OrphanTags.png) Orphaned Tags

Find independent tags whose linked hosts Revit reports as missing.

**GSI → Detail → Tags → Orphaned Tags**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Load the relevant links so that their current contents are available.

## Steps

1. Run Orphaned Tags.
2. Review the owner view of each result.
3. Open that view and check the linked element.

## Example

| Host in link | Action | Tag status | Section |
| --- | --- | --- | --- |
| Deleted | Orphaned Tags | Orphaned | Detail |

## Check your result

The report identifies orphaned tags across the host project.

## What to watch for

The check uses the Revit orphan flag. An empty or unexpected label alone does not qualify. No tag is deleted.

---

[← All tools](README.md) · [Tagged Elements →](tag-targets.md)
