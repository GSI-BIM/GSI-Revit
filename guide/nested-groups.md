[All tools](README.md) · [Health](README.md#health) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/NestedGroups.png) Nested Groups

Trace inner group instances to the groups that contain them.

**GSI → Health → Groups and options → Nested Groups**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open a host project with nested groups.

## Steps

1. Run Nested Groups.
2. Check the nesting depth and the parent IDs.
3. Select a deeply nested group and inspect the surrounding model.

## Example

| Inner | Action | Parent | Section |
| --- | --- | --- | --- |
| Bathroom | Nested Groups | Apartment | Health |

## Check your result

Rows list the immediate parent first and the outermost resolved group last.

## What to watch for

The chain follows GroupId. Attached detail groups are separate unless they are also nested members.

---

[← All tools](README.md) · [Group Differences →](group-outliers.md)
