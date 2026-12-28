[All tools](README.md) · [View Control](README.md#view-control) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/UnscopedViews.png) Missing Scope Boxes

Find views with an available scope box field set to None.

**GSI → View Control → Scope boxes → Missing Scope Boxes**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use the host project with drawing views.

## Steps

1. Run Missing Scope Boxes.
2. Filter by plan name or view type.
3. Open a row with Show to inspect its crop.

## Example

| View | Action | Box | Section |
| --- | --- | --- | --- |
| Floor plan | Missing Scope Boxes | None | View Control |

## Check your result

The report lists views without a scope box and identifies the view type.

## What to watch for

A view may intentionally have a manual crop. Views without a scope box field are omitted.

---

[← All tools](README.md) · [Shared Scope Conflict →](scope-conflicts.md)
