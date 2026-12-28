[All tools](README.md) · [View Control](README.md#view-control) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/AssignScope.png) Assign Scope Box

Apply one existing scope box to several eligible model views.

**GSI → View Control → Scope boxes → Assign Scope Box**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Verify the box orientation and keep a backup of manual crops.

## Steps

1. Choose a scope box in the host project.
2. Review the old and new assignments in the preview.
3. Select the target rows and apply.

## Example

| Old box | Action | New box | Section |
| --- | --- | --- | --- |
| East | Assign Scope Box | West | View Control |

## Check your result

The checked views use the chosen box. Revit may update their crop geometry.

## What to watch for

Primary views with children and dependent non-plan views are excluded. Template controls and read-only fields are respected.

---

[← All tools](README.md) · [Crop Settings →](crop-states.md)
