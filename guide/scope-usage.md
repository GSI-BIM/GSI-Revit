[All tools](README.md) · [View Control](README.md#view-control) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/ScopeUsage.png) Scope Box Usage

Trace each scope box to the model views that use it.

**GSI → View Control → Scope boxes → Scope Box Usage**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Open the host project with its scope boxes.

## Steps

1. Run Scope Box Usage.
2. Search for a box name or a view name.
3. Export the visible rows with Save CSV.

## Example

| Box | Action | Views | Section |
| --- | --- | --- | --- |
| East | Scope Box Usage | 4 | View Control |

## Check your result

Each row lists a box, a view count and the associated view names.

## What to watch for

A zero count does not prove a box is unused. Grids, levels and templates are outside this check.

---

[← All tools](README.md) · [Scope Box Sizes →](scope-extents.md)
