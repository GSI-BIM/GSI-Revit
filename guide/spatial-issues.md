[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/SpatialIssues.png) Room and Space Issues

Find unplaced and zero-area rooms and MEP spaces throughout the host project.

**GSI → QA → Model checks → Room and Space Issues**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Use a project with architectural rooms or MEP spaces. The scan covers all host phases.

## Steps

1. Run Room and Space Issues.
2. Separate Unplaced from Zero area using Search.
3. Inspect the boundaries of a placed item or export the list.

## Example

| Location | Action | Area | Section |
| --- | --- | --- | --- |
| Placed | Room and Space Issues | 0 m² | QA |

## Check your result

An unplaced room is listed separately from a placed room whose calculated area is zero.

## What to watch for

Unplaced items have no physical location to zoom to. Check their schedules. For zero area, inspect phase, enclosure and redundant placements.

---

[← All tools](README.md) · [Short MEP Runs →](short-segments.md)
