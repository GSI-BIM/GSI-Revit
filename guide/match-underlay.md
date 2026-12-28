[All tools](README.md) · [View Control](README.md#view-control) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.7-lab.4/Guide.html)

# ![](icons/MatchUnderlay.png) Match Underlay

Use one reference storey as the underlay on multiple floor plans.

**GSI → View Control → View templates → Match Underlay**

Hold **Shift** and click the command to read these steps in Revit without starting it.

## Before you start

Set an underlay base level on a reference plan.

## Steps

1. Choose the source floor plan.
2. Verify the base, upper limit and orientation.
3. Select target plans and apply the changes.

## Example

| Base | Action | Top | Section |
| --- | --- | --- | --- |
| Level 1 | Match Underlay | Level 2 | View Control |

## Check your result

Targets use the same project levels and underlay direction.

## What to watch for

Levels are absolute across the building. Targets with templates or dependents are excluded.

---

[← All tools](README.md) · [Match Range →](match-range.md)
