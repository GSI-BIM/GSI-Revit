[All tools](README.md) · [Health](README.md#health) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/GroupSizes.png) Group Sizes

Rank placed groups by the total direct member count of their type.

**GSI → Health → Groups and options → Group Sizes**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a project with model or detail groups.

## Steps

1. Run Group Sizes.
2. Check each instance count against its type total and number of copies.
3. Filter by type ID and click Show on one placement.

## Example

| Copies | Action | Members each | Section |
| --- | --- | --- | --- |
| 20 | Group Sizes | 15 | Health |

## Check your result

Repeated groups list the member count of each placement and the sum for its type.

## What to watch for

A nested group counts once as a direct member. The type total describes repetitions and is not a unique object count.

---

[← All tools](README.md) · [Nested Groups →](nested-groups.md)
