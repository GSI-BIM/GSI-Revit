[All tools](README.md) · [View Control](README.md#view-control) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ScopeExtents.png) Scope Box Sizes

Measure the model-aligned extents of every host scope box in metres.

**GSI → View Control → Scope boxes → Scope Box Sizes**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the model that owns the scope boxes.

## Steps

1. Run Scope Box Sizes.
2. Compare the X, Y and Z spans.
3. Select a box to investigate unexpected coverage.

## Example

| X span | Action | Z span | Section |
| --- | --- | --- | --- |
| 24 m | Scope Box Sizes | 9 m | View Control |

## Check your result

Each available bounding box has three spans in model coordinates.

## What to watch for

A rotated box may span more than its own edge length on a model axis.

---

[← All tools](README.md) · [Missing Scope Boxes →](unscoped-views.md)
