[All tools](README.md) · [Model](README.md#model) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/FamilyTree.png) Family Hierarchy

Find a parent family, its shared nested components and their nesting depth.

**GSI → Model → Relationships → Family Hierarchy**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Select a family instance or one of its shared subcomponents.

## Steps

1. Run Family Hierarchy.
2. Find the top level and the parent ID of each child.
3. Select related rows for inspection.

## Example

| Top level | Action | Depth 1 | Section |
| --- | --- | --- | --- |
| Door | Family Hierarchy | Handle | Model |

## Check your result

A shared handle nested directly in a door appears at depth 1 with the door’s ID.

## What to watch for

Revit does not expose unshared nested geometry as independent project instances. Open the family editor to inspect that geometry.

---

[← All tools](README.md) · [Find Hosts →](find-hosts.md)
