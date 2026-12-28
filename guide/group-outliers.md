[All tools](README.md) · [Health](README.md#health) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/GroupOutliers.png) Group Differences

Find instances of the same group type with unequal direct member counts.

**GSI → Health → Groups and options → Group Differences**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use the whole host project to compare every copy of each group type.

## Steps

1. Run Group Differences.
2. Compare each placement with the reported minimum and maximum.
3. Review the differing copies for intentional exclusions.

## Example

| Minimum | Action | Maximum | Section |
| --- | --- | --- | --- |
| 11 | Group Differences | 12 | Health |

## Check your result

All copies of an affected type appear, including the copies with the largest count.

## What to watch for

Equal counts do not establish identical membership or geometry. Check exclusions in Revit before editing a group.

---

[← All tools](README.md) · [Option Counts →](option-loads.md)
