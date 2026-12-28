[All tools](README.md) · [View Control](README.md#view-control) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ScopeConflicts.png) Shared Scope Conflict

Find dependent views of the same primary that use the same non-empty scope box.

**GSI → View Control → Scope boxes → Shared Scope Conflict**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a project with plans split into dependent views.

## Steps

1. Run Shared Scope Conflict.
2. Review the primary, scope box and matching siblings.
3. Open each candidate before changing its assigned box.

## Example

| Primary | Action | Same box | Section |
| --- | --- | --- | --- |
| Level 2 | Shared Scope Conflict | 2 children | View Control |

## Check your result

Each flagged child shows the other children using the same box in its group.

## What to watch for

Sharing a box across different primary plans is normal and is not flagged.

---

[← All tools](README.md) · [Assign Scope Box →](assign-scope.md)
